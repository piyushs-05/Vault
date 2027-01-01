# 02 — System boundaries, responsibilities and data flow

## Baseline

Current source root is vault_android/app/src/main/java/com/piyush/vault. Existing app is local-first, one Gradle module, Kotlin, Compose, Room database v4, Hilt, WorkManager, DataStore. The core ledger is already double-entry (LedgerStore and LedgerPlanner). No network backend in the repo at baseline; all Android transactions are local. This is proposed architecture, not implemented code.

## Decisions

- **Java 21 LTS, supported stable Spring Boot release** selected during scaffolding, Spring MVC, Jackson, Bean Validation, Spring Security Resource Server, JDBC/Spring Data JDBC or JdbcClient, PostgreSQL, Flyway, RestClient, Actuator and Testcontainers. Use Gradle/Maven wrapper and version lock. Java is Piyush's final choice to learn Spring; Rovia's hiring material mentions Java/Python/AWS, not a confirmed Spring stack. No reason to add an AI service in V0.
- One deployable modular monolith, separate HTTP and worker executors, shared PostgreSQL. On resource-constrained development devices use bounded pools. Queue tables instead of Redis/Kafka because durable leases, unique keys, transactions and ACK receipts are already necessary; avoid operating two state systems. Worker may later be a separate process using same artifact/profile.
- User account binding: production-compatible OIDC provider or development-only fixture auth. Stable server account ID maps to immutable authenticated subject; one active sandbox device supported first. Android keeps manual ledger independent of sign-in. New backend is an integration broker, not the source of truth for personal finance records.
- Use a configuration-controlled adapter; production domain and production credentials are forbidden in sandbox mode. Only Setu mock FIP(s) per verified Bridge config. Store secrets only in backend process secret store. Raw FI payload streams are transient, encrypted if a crash-safe inbox needs to persist them and deleted promptly.
- Android's ledger is authoritative for classifications, corrections and user-entered transactions; broker retains minimal consent metadata and delivery batches, never a full replicated ledger. This avoids collecting a financial dossier on our server.

## Components

~~~mermaid
flowchart LR
  User[User / Android] --> UI[Compose AA screens]
  UI --> VM[AA ViewModel + use cases]
  VM --> HTTP[Authenticated Vault HTTPS API]
  UI --> Browser[Setu hosted consent journey]
  Browser --> Setu[Setu AA Gateway sandbox]
  HTTP --> DB[(PostgreSQL consent jobs delivery)]
  Worker[Durable job worker] --> DB
  Worker --> Client[Setu adapter + token provider]
  Client --> Setu
  Setu --> FIP[Mock FIP]
  Setu --> Webhook[Authenticated event endpoint]
  Webhook --> DB
  Worker --> Normalize[Versioned FI normalizer]
  Normalize --> DB
  HTTP --> Sync[Android WorkManager fetch + ACK]
  Sync --> Room[(Room source records and ledger)]
  Room --> Screens[Accounts / History / Spending]
~~~

Arrows mean messages, not unlimited trust. Browser callback is only a UX signal; server must verify actual provider status. Provider webhook also acts as a trigger, not evidence authorizing a fetch unless its identity and persisted consent are validated and provider state is re-read. Financial data must not appear in URLs, analytics, logs, notification body previews by default or any AI prompt.

## Sequence: connect → first import → second sync

~~~mermaid
sequenceDiagram
  participant A as Android
  participant B as Vault backend
  participant P as Postgres
  participant S as Setu sandbox
  participant F as Mock FIP
  A->>B: Start consent (authenticated + idempotency key)
  B->>P: Persist request intent
  B->>S: Create consent (mock VUA + scope)
  S-->>B: Consent id and review URL
  B->>P: Persist provider correlation
  B-->>A: Opaque Vault ID + review URL
  A->>S: External hosted consent journey
  S-->>A: Return via allowlisted HTTPS app link
  S-->>B: Consent status webhook
  B->>S: Verify consent and linked accounts
  B->>P: Store current status and allowed scope
  B->>P: Schedule data session within window/frequency
  B->>S: Create data session
  S->>F: Request mock FI
  F-->>S: Available data
  S-->>B: Session update
  B->>S: Fetch ready account data
  B->>P: Store normalized delivery batch, expiry
  A->>B: Read status + obtain batch
  A->>A: Map account; atomic Room import + pending ACK
  A->>B: ACK batch with id/hash after commit
  B->>P: Keep minimal receipt; purge payload
  B->>S: Next fetch only if active, due, within scope
~~~

## Lifecycle states

Consent internal state NEW → CREATING → PENDING → ACTIVE or REJECTED. INITIATED maps to PENDING UX (actual upstream create pending). ACTIVE may transition to PAUSED, EXPIRED, REVOKE_PENDING, REVOKED or ERROR_REVIEW. PAUSED is non-fetchable until verified provider reactivation. Unknown provider state is non-fetchable. A verified terminal revocation/expiration wins over any late approved notification. A fresh consent uses a new generation, never resurrects a terminated one.

Session internal state QUEUED → CLAIMED → CREATE_PENDING → PROVIDER_PENDING → PARTIAL/READY → NORMALIZING → DELIVERY_READY → ACKED or EXPIRED / FAILED / CANCELLED. Partial is per account, never a global success. A later account update generates new distinct batch IDs for new material; no re-post of earlier records. Retryable provider error requeues bounded job; unknown outcome of POST requires reconciliation, not blind duplicate call. All transitions take consent generation into account and use compare-and-set on database row revision.

## Failure isolation table

| Failure | Expected result |
|---|---|
| App offline before approval | Keep pending server record; show pending on reopen |
| Deep link arrives before provider webhook | Request server status; do not infer active |
| Event duplicates/out of order | Idempotent inbox and authoritative state re-read |
| Session partially ready | Deliver ready accounts with coverage metadata; retry other accounts within approved frequency |
| Worker dies while fetching | Lease expiry; new worker resumes safely; uncertain POST not repeated blindly |
| Device dies between commit and ACK | Durable pending ACK in Room; resend; no duplicate ledger mutation |
| User revokes while worker running | Increment generation, cancel jobs, discard late data and deliveries |
| Delivery expires while offline | Show stale; request fresh eligible sync when active; no silent loss or new consent |
| Free host sleeping | Queue persists; report delayed, wake on subsequent authenticated call; no false near-real-time promise |

## Device and deployment mapping

Local LOQ: develop/test Spring Boot, Gradle and Android emulator. Pi: only when user explicitly restarts work, ARM Docker compatibility smoke tests with synthetic data. Oracle Always Free VM or approved Render free service: future sandbox broker, subject to capacity/terms/cost review; no existing production DocBot service modified. Neon: use a separate dedicated test database/project only if no additional charges and owner approves; never reuse DocBot tables/data. Local Docker PostgreSQL preferred. Phone: physical-device UI, deep link, process death, local commit and offline tests.

## References
[Spring Boot system requirements](https://docs.spring.io/spring-boot/system-requirements.html), [RestClient](https://docs.spring.io/spring-framework/reference/integration/rest-clients.html), [Spring Security OAuth2 resource server](https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/jwt.html), [Setu quickstart](https://docs.setu.co/data/account-aggregator/quickstart).
