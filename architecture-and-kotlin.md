# Building an M-PESA B2C Orchestrator — Part 1

## Architecture & Kotlin Foundations

> **Audience:** You have Java/Android background but are new to idiomatic Kotlin and to Spring Boot. We're going deep on the *why* behind every design decision.

---

## 1. What we're building, and why the design matters

We're building a **B2C payment orchestrator**: a backend service that businesses (or your own platform) call to send money out of their M-PESA paybill to customer phone numbers — refunds, payouts, salary disbursements, loan disbursements, winnings.

A naive version is ~50 lines: receive a request, call Safaricom's B2C API, return whatever they send back. Don't build that. It will lose money in production within a week. Here's why, and what we'll build instead.

### The five hard problems of payment orchestration

**1. Asynchrony.** M-PESA's B2C API is asynchronous. You POST a request, get a `ConversationID` back synchronously, then *minutes later* Safaricom calls a webhook URL you registered to tell you whether the payment succeeded, failed, or is stuck. Your system must handle that fan-out.

**2. Idempotency.** Networks fail. Clients retry. Without idempotency, a retry of "send Mary KES 5,000" sends her KES 10,000. In payments, this is the single most expensive bug you can ship.

**3. State.** Every transaction has a lifecycle: `PENDING → ACCEPTED_BY_MPESA → COMPLETED | FAILED | TIMED_OUT`. You need durable, queryable state — not just logs.

**4. Reconciliation.** Sometimes the callback never arrives. Sometimes you crash before persisting it. You need a reconciliation job that asks M-PESA "what really happened to transaction X?" and corrects your state.

**5. Security.** B2C credentials let you move real money. Leaked credentials = bank account drained. Callback endpoints are publicly reachable — anyone can POST to them claiming to be Safaricom.

Every architectural decision below traces back to one of these five.

---

## 2. The system at a glance

```
┌─────────────┐                                  ┌──────────────────┐
│   Flutter   │  1. POST /payouts (idempotent)   │   Kotlin/Spring  │
│     App     │ ───────────────────────────────► │   Orchestrator   │
│             │ ◄─────────────────────────────── │                  │
└─────────────┘  2. 202 Accepted + payoutId      │  ┌────────────┐  │
       ▲                                          │  │ PostgreSQL │  │
       │  6. Push update                          │  │  (state)   │  │
       │     (SSE / polling)                      │  └────────────┘  │
       │                                          │                  │
       │                                          │  ┌────────────┐  │
       │                                          │  │ Reconciler │  │
       │                                          │  │  (cron)    │  │
       │                                          │  └────────────┘  │
       │                                          └──────────────────┘
       │                                                  │   ▲
       │                                       3. B2C API │   │ 4. Result callback
       │                                                  ▼   │
       │                                          ┌──────────────────┐
       │                                          │ Safaricom Daraja │
       │                                          │  (M-PESA Core)   │
       │                                          └──────────────────┘
       │                                                  │
       │                                       5. SMS confirmation
       │                                                  ▼
       │                                          ┌──────────────┐
       └──────────────────────────────────────────│   Customer   │
                                                  └──────────────┘
```

**The cardinal rule:** the API call from Flutter is synchronous and fast (returns in <200ms). Everything else happens in the background. Flutter never blocks on M-PESA.

### CS reasoning: why async at every boundary?

Synchronous B2C would mean Flutter holds an HTTP connection open for 5-30 seconds waiting for Safaricom's callback. That's bad for four reasons:

1. **Connection pool exhaustion.** A surge of 1,000 concurrent requests holding connections for 10s each = 10,000 connection-seconds of server resources tied up doing nothing.
2. **Mobile network unreliability.** The phone's TCP connection might drop mid-payment. Did the payment go through? You don't know.
3. **No retry semantics.** If Flutter retries on timeout, you double-pay.
4. **Bad UX.** Spinners for 10+ seconds make users tap "back" or kill the app.

The async pattern (202 Accepted + ID, then push update) is the same pattern Stripe, Square, and every serious payment processor uses. It's not over-engineering — it's the *only* correct design.

---

## 3. The technology stack and why each choice matters

| Layer | Choice | Why |
|---|---|---|
| Language (backend) | **Kotlin** | Null safety + coroutines + Java ecosystem |
| Framework | **Spring Boot 3 + WebFlux** | Non-blocking I/O, ideal for orchestration |
| Persistence | **PostgreSQL + R2DBC** | ACID transactions + reactive driver |
| Migrations | **Flyway** | Versioned schema, reproducible |
| HTTP client | **WebClient** (Spring's reactive client) | Non-blocking, integrates with coroutines |
| Serialization | **kotlinx.serialization** | Compile-time, no reflection |
| Build | **Gradle (Kotlin DSL)** | Type-safe build scripts |
| Tests | **JUnit 5 + Testcontainers** | Real Postgres in tests, not mocks |
| Frontend | **Flutter 3 + Riverpod** | Compile-safe state, no BuildContext drilling |
| Frontend API | **Dio + Retrofit (via retrofit_generator)** | Type-safe HTTP, codegen |

> ❗ **WebFlux vs MVC.** Spring has two web stacks. **MVC** uses one thread per request (blocking). **WebFlux** uses an event loop (non-blocking, like Node.js). For an orchestrator that mostly waits on external APIs and DB calls, WebFlux is dramatically more efficient. The cost: harder mental model. We'll use coroutines to make WebFlux feel like synchronous code.

---

## 4. Kotlin for Java/Android developers — the parts that matter for this project

You don't need a full Kotlin course. You need to deeply understand these eight things, because they'll appear on every page of our code.

### 4.1 `val` vs `var` — and why immutability is a correctness tool, not a style preference

```kotlin
val payoutId: String = "p_abc123"   // Cannot be reassigned. Like `final` in Java.
var attempts: Int = 0                // Can be reassigned.
attempts += 1                        // Fine.
// payoutId = "p_xyz"                // Compile error.
```

**Why we default to `val`:** in concurrent code (which all payment code is), shared mutable state is the source of nearly all bugs. If `payoutId` can't change after the request is parsed, no coroutine can corrupt it. The compiler enforces this. The discipline is: write `val`, change to `var` only when you must.

> **CS angle.** This is the same reasoning behind functional programming's preference for immutable data structures. Immutable values are *referentially transparent*: any two reads return the same value, which means the compiler (and your brain) can reason locally about code instead of tracing every possible mutation across threads.

### 4.2 Null safety — the type system encodes "can be missing"

```kotlin
val phoneNumber: String = "254712345678"      // Cannot be null. Ever.
val middleName: String? = null                // The `?` makes it nullable.

// middleName.length                          // Compile error. Could NPE.
val len: Int? = middleName?.length            // Safe call. Returns null if null.
val safeLen: Int = middleName?.length ?: 0    // Elvis: default if null.
val forceLen: Int = middleName!!.length       // !! = "I swear it's not null. If I'm wrong, crash."
```

**Why this matters for payments:** in Java, every reference is implicitly nullable. You guess which fields might be null and add defensive checks. In production, you find out the hard way when an NPE in the callback handler causes you to mark a successful payment as failed.

In Kotlin, **the type system is the documentation**. `String` means it's there. `String?` means handle the missing case. The compiler refuses to forget.

### 4.3 Data classes — value objects without boilerplate

```kotlin
data class PayoutRequest(
    val idempotencyKey: String,
    val phoneNumber: String,
    val amountKes: Long,
    val reason: String
)
```

This one declaration gives you:
- A constructor.
- `equals()` based on field values (two requests with identical fields are equal).
- `hashCode()` consistent with `equals()`.
- `toString()` that prints all fields.
- `copy()` that returns a modified version: `req.copy(amountKes = 100)`.
- Destructuring: `val (key, phone, amount, reason) = req`.

In Java, this is 80+ lines with Lombok or 200 lines without. In payments, where you're constantly passing typed value objects through layers, this matters enormously.

> **CS angle.** Data classes implement the **value semantics** of records (Java 14+, but Kotlin had them first and better). They're algebraic product types: `PayoutRequest = String × String × Long × String`. The `copy` method gives you cheap structural sharing — important when you want to transform a value through a pipeline without mutating it.

### 4.4 Sealed classes — closed sets of states, checked at compile time

```kotlin
sealed class PayoutState {
    object Pending : PayoutState()
    object AcceptedByMpesa : PayoutState()
    data class Completed(val mpesaReceipt: String) : PayoutState()
    data class Failed(val errorCode: String, val message: String) : PayoutState()
    object TimedOut : PayoutState()
}
```

A `PayoutState` value is *exactly one of* those five. The compiler knows this. When you write a `when` on it:

```kotlin
val message: String = when (state) {
    is PayoutState.Pending -> "Waiting..."
    is PayoutState.AcceptedByMpesa -> "M-PESA processing..."
    is PayoutState.Completed -> "Done. Receipt: ${state.mpesaReceipt}"
    is PayoutState.Failed -> "Failed: ${state.message}"
    is PayoutState.TimedOut -> "Timed out — reconciling"
    // If you omit a case, COMPILE ERROR.
}
```

This is the killer feature for state machines. The compiler enforces exhaustiveness. When you add a new state (say, `Reversed`), the compiler shows you every `when` block that needs updating. You will never forget to handle a state.

> **CS angle.** Sealed classes are **algebraic sum types** (also called tagged unions or discriminated unions). Combined with data classes (product types), Kotlin gives you full algebraic data types. This is how Haskell, OCaml, and Rust model state, and why their compilers can prove your state handling is complete. Java's `sealed` keyword in 17+ is the same idea, retrofitted.

### 4.5 Extension functions — adding methods without inheritance

```kotlin
fun String.toMsisdn(): String =
    when {
        startsWith("254") -> this
        startsWith("0") -> "254" + drop(1)
        startsWith("+254") -> drop(1)
        else -> error("Invalid Kenyan phone format: $this")
    }

// Usage:
val msisdn = "0712345678".toMsisdn()  // "254712345678"
```

**Why this matters:** in Java you'd write `PhoneUtils.toMsisdn(phone)`. Extensions let you write `phone.toMsisdn()` — methods that *feel* native on a type you don't own (`String` is owned by the standard library). Tighter API surface, more discoverable code, no utility class soup.

> **CS angle.** Extensions are syntactic sugar over static methods (the compiler generates `PhoneUtilsKt.toMsisdn(String)` under the hood). Dispatched statically, not virtually — you can't override them from a subclass. The benefit is purely ergonomic, but ergonomics drive correctness: code that's easier to read has fewer bugs.

### 4.6 Coroutines — the heart of our async story

This is the big one. Skim now, master as we go.

```kotlin
suspend fun initiatePayout(req: PayoutRequest): Payout {
    val payout = db.insert(req)                    // suspends, doesn't block
    val response = mpesaClient.sendB2c(payout)     // suspends, doesn't block
    return db.update(payout.copy(state = ...))     // suspends, doesn't block
}
```

`suspend` means: this function may pause and resume later. While paused, the thread that was running it is *free to run other coroutines*. One thread can be in the middle of handling thousands of suspended payouts simultaneously.

Compare to Java's blocking model: one thread per in-flight request, sleeping on I/O. With B2C callbacks taking ~10 seconds, even 1,000 concurrent payouts means 1,000 threads — most operating systems start choking around 5,000–10,000 threads.

> **CS angle.** Coroutines are **cooperatively scheduled** user-space tasks. The compiler rewrites `suspend` functions into **state machines** — each `suspend` call becomes a checkpoint where the coroutine can be paused, its state captured in a small object, and resumed later (possibly on a different thread). This is the **continuation-passing style (CPS) transformation** done automatically. Same model as async/await in JS, C#, Python; same model as goroutines, but more explicit about suspension points.

The key insight for our project: **coroutines let you write async code that *reads* sequentially**. No callback pyramids, no `.thenCompose()` chains, no `Mono<Mono<X>>` hell.

### 4.7 Result and `runCatching` — errors as values

```kotlin
val result: Result<MpesaResponse> = runCatching {
    mpesaClient.sendB2c(req)
}

result.fold(
    onSuccess = { res -> saveAcceptedState(res) },
    onFailure = { ex -> saveFailedState(ex) }
)
```

We'll use this sparingly (exceptions still have their place), but for orchestration boundaries — where "M-PESA returned an error" is a *business outcome*, not a *bug* — modeling failure as a value is cleaner than try/catch sprinkled everywhere.

### 4.8 Scope functions: `let`, `also`, `apply`, `run`, `with`

The four you'll see most:

```kotlin
// let: transform a non-null value
val length: Int? = nullableString?.let { it.length }

// also: side effect, return original
val payout = db.findById(id).also { log.info("Found payout $it") }

// apply: configure an object, return it
val client = WebClient.builder().apply {
    baseUrl("https://api.safaricom.co.ke")
    defaultHeader("Accept", "application/json")
}.build()

// run: scoped computation
val msg = payout.run { "Payout $id for $amountKes to $phoneNumber" }
```

Don't overuse these — when overdone they make code unreadable. Use them when they make intent clearer.

---

## 5. Project layout

Here's the structure we'll build over the tutorial. Each layer has a single responsibility — this is *hexagonal architecture* (ports and adapters), which we'll explain as we go.

```
mpesa-orchestrator/
├── backend/
│   ├── build.gradle.kts
│   ├── src/main/kotlin/io/openclaw/mpesa/
│   │   ├── MpesaOrchestratorApplication.kt
│   │   ├── api/                          # HTTP layer (controllers + DTOs)
│   │   │   ├── PayoutController.kt
│   │   │   ├── CallbackController.kt
│   │   │   └── dto/
│   │   ├── domain/                       # Pure business logic, no Spring
│   │   │   ├── Payout.kt
│   │   │   ├── PayoutState.kt
│   │   │   ├── PayoutService.kt
│   │   │   └── ports/                    # Interfaces the domain depends on
│   │   │       ├── PayoutRepository.kt
│   │   │       └── MpesaClient.kt
│   │   ├── infra/                        # Adapters (implementations of ports)
│   │   │   ├── persistence/
│   │   │   │   └── PayoutRepositoryR2dbc.kt
│   │   │   ├── mpesa/
│   │   │   │   ├── DarajaClient.kt
│   │   │   │   ├── DarajaAuth.kt
│   │   │   │   └── SecurityCredentialEncryptor.kt
│   │   │   └── reconciliation/
│   │   │       └── ReconciliationJob.kt
│   │   ├── config/
│   │   │   ├── SecurityConfig.kt
│   │   │   ├── WebClientConfig.kt
│   │   │   └── AppProperties.kt
│   │   └── shared/                       # Cross-cutting utilities
│   │       ├── Money.kt
│   │       ├── Msisdn.kt
│   │       └── IdempotencyKey.kt
│   ├── src/main/resources/
│   │   ├── application.yml
│   │   └── db/migration/                 # Flyway migrations
│   │       └── V1__init.sql
│   └── src/test/kotlin/...
│
└── flutter_app/
    ├── pubspec.yaml
    └── lib/
        ├── main.dart
        ├── core/
        │   ├── api/                      # Dio + Retrofit
        │   ├── errors/
        │   └── theme/
        ├── features/
        │   └── payout/
        │       ├── data/                 # Repository implementations
        │       ├── domain/               # Models + repository contracts
        │       └── presentation/         # Widgets + state (Riverpod)
        └── shared/widgets/
```

### Why split `domain/`, `api/`, and `infra/`?

This is **hexagonal architecture** (Alistair Cockburn, 2005). The principle:

- `domain/` is pure business logic. It depends on **nothing** outside itself except its own port interfaces. No Spring, no Postgres, no HTTP. You could run it in a desert island JVM.
- `api/` and `infra/` are *adapters* — they translate between the outside world (HTTP, DB, M-PESA) and the domain's vocabulary.
- The domain defines **ports** (interfaces like `MpesaClient`); the infra layer provides **adapters** (concrete implementations like `DarajaClient`).

**Why bother?**

1. **Testability.** You can test `PayoutService` without spinning up Postgres or M-PESA. Just swap in a fake `PayoutRepository` and `MpesaClient`.
2. **Replaceability.** Today: Daraja. Tomorrow: maybe a direct M-PESA core integration, or Airtel Money, or an internal M-PESA API. Only the adapter changes; domain is untouched.
3. **Reasoning.** When you read `PayoutService.kt`, you see pure business rules without Spring annotations or SQL noise. The intent is loud.

> **CS angle.** This is the *Dependency Inversion Principle* (the D in SOLID). High-level modules (domain) don't depend on low-level modules (infrastructure); both depend on abstractions (ports). The dependency arrows all point *inward* toward the domain — also called *clean architecture* (Robert Martin), *onion architecture* (Jeffrey Palermo), or *ports & adapters* (Cockburn). Same idea, different names.

---

## 6. Setting up the project

### 6.1 Prerequisites

You need:
- **JDK 21** (LTS, gives us virtual threads as a fallback option). On Mac/Linux, [SDKMAN](https://sdkman.io/) is the cleanest installer: `sdk install java 21.0.5-tem`.
- **Docker** (for Postgres in dev and Testcontainers in tests).
- **Flutter 3.24+** (for Part 4).
- A **Safaricom Daraja sandbox account** — sign up at https://developer.safaricom.co.ke. Free, no review.

### 6.2 Generate the Gradle project

```bash
mkdir mpesa-orchestrator && cd mpesa-orchestrator
```

Use Spring Initializr via curl (or visit https://start.spring.io and pick the same options):

```bash
curl https://start.spring.io/starter.zip \
  -d type=gradle-project-kotlin \
  -d language=kotlin \
  -d bootVersion=3.3.4 \
  -d baseDir=backend \
  -d groupId=io.openclaw \
  -d artifactId=mpesa-orchestrator \
  -d name=mpesa-orchestrator \
  -d packageName=io.openclaw.mpesa \
  -d javaVersion=21 \
  -d dependencies=webflux,data-r2dbc,postgresql,flyway,validation,security,actuator,configuration-processor \
  -o starter.zip

unzip starter.zip && rm starter.zip && cd backend
```

> **CS angle on Initializr:** it's a code generator for build configs. Beats hand-writing Gradle for the 30 transitive dependencies needed for a Spring app. The output is just text — you'll edit it freely afterward.

### 6.3 `build.gradle.kts` — what's actually in here

Open `backend/build.gradle.kts`. You'll see something like this. I've annotated every important line.

```kotlin
plugins {
    kotlin("jvm") version "1.9.25"               // Kotlin compiler plugin
    kotlin("plugin.spring") version "1.9.25"     // Auto-opens Spring classes (more below)
    id("org.springframework.boot") version "3.3.4"
    id("io.spring.dependency-management") version "1.1.6"
    kotlin("plugin.serialization") version "1.9.25"  // For kotlinx.serialization
}

group = "io.openclaw"
version = "0.1.0"

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(21)
    }
}

dependencies {
    // Core Spring
    implementation("org.springframework.boot:spring-boot-starter-webflux")
    implementation("org.springframework.boot:spring-boot-starter-data-r2dbc")
    implementation("org.springframework.boot:spring-boot-starter-security")
    implementation("org.springframework.boot:spring-boot-starter-validation")
    implementation("org.springframework.boot:spring-boot-starter-actuator")

    // Kotlin-specific
    implementation("com.fasterxml.jackson.module:jackson-module-kotlin")
    implementation("io.projectreactor.kotlin:reactor-kotlin-extensions")
    implementation("org.jetbrains.kotlin:kotlin-reflect")
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-reactor")
    implementation("org.jetbrains.kotlinx:kotlinx-serialization-json:1.7.3")

    // Persistence
    runtimeOnly("org.postgresql:r2dbc-postgresql")
    runtimeOnly("org.postgresql:postgresql")    // Flyway needs JDBC driver
    implementation("org.flywaydb:flyway-core")
    implementation("org.flywaydb:flyway-database-postgresql")

    // Tests
    testImplementation("org.springframework.boot:spring-boot-starter-test")
    testImplementation("io.projectreactor:reactor-test")
    testImplementation("org.jetbrains.kotlinx:kotlinx-coroutines-test")
    testImplementation("org.springframework.security:spring-security-test")
    testImplementation("org.testcontainers:postgresql:1.20.2")
    testImplementation("org.testcontainers:junit-jupiter:1.20.2")
    testImplementation("org.testcontainers:r2dbc:1.20.2")
}

kotlin {
    compilerOptions {
        freeCompilerArgs.addAll("-Xjsr305=strict")  // Treat Java's @Nullable strictly
    }
}

tasks.withType<Test> {
    useJUnitPlatform()
}
```

**Two things deserve special attention.**

#### `kotlin("plugin.spring")` — the `all-open` problem

Kotlin classes are `final` by default. This is good design (Effective Java item 19: "Design and document for inheritance or else prohibit it"). But Spring uses **CGLIB proxies** for `@Transactional`, `@Component`, `@Configuration` — and CGLIB proxies subclass your class at runtime, which requires the class to be `open`.

Without help, every Spring service in Kotlin would need `open class`. The `plugin.spring` compiler plugin automatically opens classes annotated with Spring stereotypes. Magic, but the *right* kind of magic.

> **CS angle.** Proxy-based AOP (Aspect-Oriented Programming) intercepts method calls to weave in cross-cutting concerns like transaction management. CGLIB does this by generating a subclass; JDK dynamic proxies do it via interface implementation. Spring uses CGLIB when you annotate a class directly, JDK proxies when you have interface-only beans. Either way, the proxy needs *some* extensibility surface.

#### `-Xjsr305=strict`

When Kotlin code calls Java code, Java's "anything can be null" leaks in. JSR-305 (`@Nullable`, `@NonNull`) annotations let library authors signal nullability. `-Xjsr305=strict` tells Kotlin: treat those annotations as binding. Without this, you'd silently lose null safety at the Kotlin/Java boundary — a slow-leaking foot-gun.

### 6.4 `application.yml` — configuration as code

Create `backend/src/main/resources/application.yml`:

```yaml
spring:
  application:
    name: mpesa-orchestrator
  r2dbc:
    url: r2dbc:postgresql://localhost:5432/mpesa
    username: mpesa
    password: ${DB_PASSWORD:devpassword}      # env var with fallback for dev
  flyway:
    url: jdbc:postgresql://localhost:5432/mpesa
    user: mpesa
    password: ${DB_PASSWORD:devpassword}
    locations: classpath:db/migration

mpesa:
  base-url: https://sandbox.safaricom.co.ke
  consumer-key: ${MPESA_CONSUMER_KEY}         # no fallback — must be set
  consumer-secret: ${MPESA_CONSUMER_SECRET}
  shortcode: ${MPESA_SHORTCODE}                # the B2C paybill
  initiator-name: ${MPESA_INITIATOR_NAME}
  initiator-password: ${MPESA_INITIATOR_PASSWORD}
  certificate-path: classpath:certs/sandbox-cert.cer
  callback-base-url: ${PUBLIC_CALLBACK_URL}    # e.g. https://api.yourdomain.com

server:
  port: 8080

logging:
  level:
    io.openclaw.mpesa: DEBUG
    org.springframework.r2dbc: DEBUG
```

> **CS angle on `${VAR:default}` syntax.** This is *parameter expansion with a default*. Spring resolves placeholders against the environment first, then `application.yml`, then defaults. **Never** put secrets in YAML. Secrets always come from environment variables (or a secret manager like Vault, AWS Secrets Manager, GCP Secret Manager) so they don't end up in Git history.

### 6.5 Run Postgres locally

Create `backend/docker-compose.yml`:

```yaml
services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_USER: mpesa
      POSTGRES_PASSWORD: devpassword
      POSTGRES_DB: mpesa
    ports:
      - "5432:5432"
    volumes:
      - mpesa_pgdata:/var/lib/postgresql/data

volumes:
  mpesa_pgdata:
```

Start it:

```bash
docker compose up -d
```

### 6.6 First migration

Create `backend/src/main/resources/db/migration/V1__init.sql`:

```sql
-- Why this schema looks the way it does:
-- 1. payout_id is a string (e.g., "p_01HQK...") not UUID/serial — we use ULIDs/CUIDs
--    which are sortable AND opaque to clients (no info leak about volume).
-- 2. idempotency_key is UNIQUE — the database enforces idempotency at the
--    storage layer. Even if two app instances race, only one INSERT wins.
-- 3. amount_kes is BIGINT (cents would be over-engineering for KES; M-PESA
--    doesn't deal in fractional shillings). NEVER use floating point for money.
-- 4. state is a string, not an enum, because we want to evolve states without
--    a schema migration every time.
-- 5. Timestamps are TIMESTAMPTZ — always store UTC with timezone info.
-- 6. version column is for optimistic locking (we'll cover in Part 2).

CREATE TABLE payouts (
    payout_id           VARCHAR(40)   PRIMARY KEY,
    idempotency_key     VARCHAR(64)   NOT NULL UNIQUE,
    phone_number        VARCHAR(15)   NOT NULL,
    amount_kes          BIGINT        NOT NULL CHECK (amount_kes > 0),
    reason              VARCHAR(255)  NOT NULL,
    state               VARCHAR(32)   NOT NULL,
    mpesa_conversation_id  VARCHAR(64),
    mpesa_originator_conversation_id VARCHAR(64),
    mpesa_receipt       VARCHAR(64),
    error_code          VARCHAR(32),
    error_message       TEXT,
    version             INTEGER       NOT NULL DEFAULT 0,
    created_at          TIMESTAMPTZ   NOT NULL DEFAULT NOW(),
    updated_at          TIMESTAMPTZ   NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_payouts_state_updated_at
    ON payouts (state, updated_at)
    WHERE state IN ('PENDING', 'ACCEPTED_BY_MPESA');
-- ^ Partial index. Reconciliation only cares about non-terminal states.
--   Partial indexes are tiny and fast — Postgres only stores matching rows.

CREATE INDEX idx_payouts_mpesa_conversation_id
    ON payouts (mpesa_conversation_id)
    WHERE mpesa_conversation_id IS NOT NULL;
-- ^ For callback lookups. Partial again — most rows have no conversation_id yet.
```

> **CS angle on partial indexes.** A B-tree index on a column with mostly-null values wastes space. Partial indexes (`WHERE` clause on `CREATE INDEX`) only index rows matching the predicate. For our state-machine table where 99.9% of rows are eventually `COMPLETED` (terminal), the partial index on `state IN ('PENDING', 'ACCEPTED_BY_MPESA')` stays *constantly small* — typically just the in-flight payouts from the last few hours. That's the difference between a 10ms reconciliation scan and a 10-second one at scale.

> **CS angle on money types.** Never use `FLOAT` or `DOUBLE` for currency. IEEE 754 binary floating point cannot represent 0.10 exactly. Cumulative rounding errors will cost you real money over millions of transactions. Use `BIGINT` (smallest currency unit) or `DECIMAL(precision, scale)`. For KES, where M-PESA only operates in whole shillings, `BIGINT` is perfect.

### 6.7 The simplest possible main class

Replace `backend/src/main/kotlin/io/openclaw/mpesa/MpesaOrchestratorApplication.kt`:

```kotlin
package io.openclaw.mpesa

import org.springframework.boot.autoconfigure.SpringBootApplication
import org.springframework.boot.runApplication
import org.springframework.boot.context.properties.ConfigurationPropertiesScan

@SpringBootApplication
@ConfigurationPropertiesScan
class MpesaOrchestratorApplication

fun main(args: Array<String>) {
    runApplication<MpesaOrchestratorApplication>(*args)
}
```

**Line by line:**

- `@SpringBootApplication` is shorthand for three annotations: `@Configuration` (this class can define beans), `@EnableAutoConfiguration` (Spring should auto-wire components based on classpath), and `@ComponentScan` (find `@Service`, `@Repository`, etc. in this package and below).
- `@ConfigurationPropertiesScan` finds `@ConfigurationProperties` classes (we'll add one next).
- `runApplication<T>(*args)` is a Kotlin inline function. The `<T>` reified type param lets Spring know which class to bootstrap. `*args` is the **spread operator** — it expands `Array<String>` into varargs.
- The class body is empty. In Kotlin, an empty class needs no `{}`.

Run it:

```bash
./gradlew bootRun
```

You should see Spring start up, Flyway create the `payouts` table, and the server listen on port 8080. Hit `http://localhost:8080/actuator/health` — you'll get `{"status":"UP"}`.

### 6.8 Strongly-typed configuration

Now let's load our M-PESA config with type safety. Create `backend/src/main/kotlin/io/openclaw/mpesa/config/AppProperties.kt`:

```kotlin
package io.openclaw.mpesa.config

import org.springframework.boot.context.properties.ConfigurationProperties

@ConfigurationProperties(prefix = "mpesa")
data class MpesaProperties(
    val baseUrl: String,
    val consumerKey: String,
    val consumerSecret: String,
    val shortcode: String,
    val initiatorName: String,
    val initiatorPassword: String,
    val certificatePath: String,
    val callbackBaseUrl: String
)
```

**Why this matters:**

- **No `@Value` strings.** `@Value("\${mpesa.consumer-key}")` is stringly-typed. Typos throw at runtime. `MpesaProperties` is checked at compile time.
- **Single source of truth.** All M-PESA config lives in one class. New service that needs it? Inject `MpesaProperties`.
- **Test friendly.** In tests you instantiate `MpesaProperties("http://wiremock", "key", ...)` directly. No Spring context required.
- **kebab-case → camelCase** is automatic in Spring Boot. `consumer-key` in YAML maps to `consumerKey` in Kotlin.

> **CS angle.** This is **parse, don't validate** (Alexis King, 2019) applied to config. Instead of treating config as untyped strings everywhere and validating at point-of-use, parse it once into a typed value at startup. If config is wrong, the app fails to start — fail fast, fail loud. The alternative — discovering a missing `MPESA_CONSUMER_KEY` only when the first payment comes in at 2am — is much worse.

---

## 7. Where we are, and what's next

You now have:

1. A clear mental model of the full system and the five hard problems.
2. The Kotlin foundations you need to read every line of the codebase.
3. An empty but correctly-configured Spring Boot app, with PostgreSQL running, a migrated schema, and typed config.
4. A defensible reason for every architectural choice.

**In Part 2 we tackle the core orchestration logic:**

- Modeling `Payout` and `PayoutState` as a state machine.
- The `PayoutService` — initiating a payout idempotently.
- R2DBC repository with optimistic locking (the `version` column).
- Why we use a single transaction with `INSERT ... ON CONFLICT` for the idempotency hot path.
- Generating ULIDs in Kotlin and why they beat UUIDs for payments.
- Coroutines deep-dive: `suspend`, `CoroutineScope`, structured concurrency, and where each fits.

**In Part 3 we integrate with Daraja:**

- OAuth token caching with `Mutex` (preventing thundering herd).
- The `SecurityCredential` — encrypting the initiator password with M-PESA's public RSA cert. We'll walk through every byte of the encryption.
- WebClient + coroutines + retry/backoff with circuit breaker semantics.
- The callback controller, HMAC signature verification, and replay protection.
- The reconciliation job that handles missing callbacks.

**In Part 4 we build the Flutter app:**

- Project structure, dependency injection with Riverpod.
- Type-safe API with Retrofit.
- The "submit then watch" pattern: optimistic UI, polling/SSE for updates.
- Idempotency keys generated client-side, persisted across app restarts.
- Error handling, retry, network state.

Read this part again before moving on. The Kotlin sections and the architecture diagram are the foundations everything else builds on.
