# 04 — Spring Boot backend: implementation contracts

## Chosen design

Java 21, supported stable Spring Boot and MVC, Jackson JSON DTOs, Jakarta Validation, Spring Security OAuth2 Resource Server, PostgreSQL and Flyway, JdbcClient/Spring Data JDBC with explicit SQL for lock/lease/CAS, RestClient, Micrometer/Actuator, JUnit + Testcontainers. Select compatible versions with Spring Initializr when starting implementation, commit wrapper and dependency lock. Keep one app, one database, API executor and bounded worker executor. Avoid WebFlux, Spring Cloud, Kubernetes, Kafka or Redis for this prototype. Reason: simpler transactions, persistence, predictable control flow and learning curve; blocking I/O needs bounded concurrency, not fake async.

## Proposed source tree

~~~text
backend/
  build.gradle.kts
  src/main/java/dev/piyushs/vault/aa/
    VaultAaApplication.java
    config/
      AaProperties.java
      RestClientConfig.java
      SecurityConfig.java
      ClockConfig.java
      WorkerConfig.java
    auth/
      Actor.java
      ActorResolver.java
      DeviceService.java
    api/
      ConnectionController.java
      SyncController.java
      DeliveryController.java
      SetuWebhookController.java
      ConsentReturnController.java
      ApiExceptionHandler.java
      dto/
    domain/
      ConsentPolicy.java
      ConsentState.java
      SyncState.java
      AccountAlias.java
      NormalizedObservation.java
      CoverageWindow.java
    application/
      ConsentService.java
      ConsentLifecycle.java
      SessionService.java
      SyncPlanner.java
      DeliveryService.java
      RevocationService.java
      RetentionService.java
      OwnershipGuard.java
    provider/
      AaGateway.java
      setu/SetuGateway.java
      setu/SetuTokenProvider.java
      setu/SetuConsentMapper.java
      setu/SetuDepositDecoder.java
      fake/FakeGateway.java
    persistence/
      ConsentRepository.java
      AccountAliasRepository.java
      SyncJobRepository.java
      SessionRepository.java
      WebhookInboxRepository.java
      DeliveryRepository.java
    worker/
      JobPoller.java
      JobLeaseService.java
      ConsentReconcileJob.java
      CreateSessionJob.java
      FetchSessionJob.java
      ExpirySweepJob.java
    security/
      PayloadCipher.java
      WebhookAuthenticator.java
      Redaction.java
    observability/
      Metrics.java
  src/main/resources/application.yml
  src/main/resources/db/migration/V1__aa_control_plane.sql
  src/test/java/... (unit, provider contract, API, PostgreSQL integration)
~~~

No actual source file is being added in architecture-only branch. Avoid one class per trivial getter; these are responsibility boundaries. A controller validates/authenticates, invokes one use-case service and maps DTO/error; it does not call repositories or provider directly. No business logic in RestClient configuration. Repository owns SQL, service owns transactional intent. Inject Clock, UUID generator and deterministic fixture gateway for tests.

## Public HTTP API — Vault's own stable contracts (not Setu paths)

Prefix /api/v1/aa. JSON unless browser redirect. Authorization bearer from selected OIDC provider, validate issuer, signature, audience, expiry and subject. For local-only synthetic tests support a test profile fixture identity, unavailable outside local test. Never use a caller supplied user_id for ownership.

| Verb/path | Request | Response / behavior |
|---|---|---|
| POST /connections | approved test VUA, consentPreset=DEPOSIT_SANDBOX, idempotency key header | 202 {connectionId,status,reviewUrl?}; idempotent per owner; start async create if not ready |
| GET /connections | none | 200 list {id,status,consentExpiresAt,accounts,lastSyncedAt,reason}; owner only |
| GET /connections/{id} | none | 200 current local state, links and consent scope; no raw FI |
| GET /connections/{id}/review-url | none | 200 short-lived reviewUrl if pending, otherwise 409 status; not cached |
| POST /connections/{id}/refresh-status | idempotency key | 202 schedule GET provider state; never create new session on callback alone |
| POST /connections/{id}/sync | optional requested mode initial/incremental, idempotency key | 202 {syncId,status,dueAfter}; 409 if inactive/expired, 429 if rate limited |
| GET /syncs/{syncId} | none | 200 {status,accountCoverage,rejectedCount,nextRetryAt,reason} |
| GET /deliveries?after={opaqueCursor}&limit=20 | cursor bound to owner/device | 200 ready nonexpired metadata list, opaque nextCursor |
| GET /deliveries/{deliveryId} | none | 200 immutable versioned normalized payload with schemaVersion,digest,expiresAt; 410 if expired/revoked |
| POST /deliveries/{id}/ack | digest, applied/rejected counts, clientCommitId | 200 receipt. Identical replay returns same receipt; mismatch 409. Never delete payload before commit acknowledgment |
| POST /connections/{id}/disconnect | idempotency key, user explicitly confirms | 202 local block immediate, remote revoke job; state REVOKE_PENDING until confirmed |
| DELETE /connections/{id}/data | confirmation and authenticated explicit delete | 202 cancel deliveries, purge broker data, audit deletion request. Local purge is separate and must preserve unrelated records |
| GET /health/live, /health/ready | minimal response only | liveness and DB/migration readiness (no credentials/provider data); no chargeable operations |

Browser callback /aa/return: validate known opaque connection+nonce; redirect only to fixed verified Android App Link (never arbitrary redirect URL). Never return bearer token or raw Setu payload in query. Signed link state not a replacement for Android-authenticated GET. Webhook /internal/webhooks/setu/aa uses independent authentication per provider, no user auth bypass elsewhere.

### Error model

Return RFC-style problem details: code, safeMessage, requestId, retryable, retryAfterSeconds?; never provider raw body. 400 malformed date/missing required field, 401 invalid auth, 404 not found including wrong owner (avoid ID oracle), 409 invalid lifecycle/mismatch, 410 expired batch, 429 rate limit, 503 temporary infrastructure unavailable. Distinguish queued/partial/stale from actual error. Android maps types to UX; do not retry permanent inputs.

### Example delivery contract

~~~json
{
  "schemaVersion": 1,
  "deliveryId": "opaque-uuid",
  "connectionId": "opaque-uuid",
  "consentGeneration": 1,
  "observedAt": "2021-06-30T12:00:00Z",
  "expiresAt": "future-iso-utc-timestamp",
  "accounts": [{
    "aliasId":"opaque-uuid",
    "institutionLabel":"Mock Bank",
    "maskedSuffix":"1234",
    "currency":"INR",
    "summary":{"balanceMinor":125050,"asOf":"2021-06-30T10:00:00Z"},
    "coverage":{"from":"2021-01-01T00:00:00Z","to":"2021-06-30T23:59:59Z","status":"COMPLETE"},
    "observations":[{"sourceKey":"opaque-stable-id","direction":"DEBIT","amountMinor":3500,"occurredAt":"2021-06-02T10:30:00Z","valueDate":"2021-06-02","narration":"Synthetic example","mode":"UPI","balanceAfterMinor":125050}]
  }],
  "digest":"sha256-of-defined-canonical-payload"
}
~~~

All money integers; choose JSON integer with safe bound matching Kotlin Long, Java checked arithmetic and server contract. Currency initially INR only. Digest must use a canonical representation (e.g., canonical JSON stable ordering defined in contract; exclude digest field) or store/hash exact serialized immutable payload bytes and send base64 bytes; choose latter if canonicalization complexity outweighs readability. Do not recompute from reserialized Java/Android object without agreed serialization. Test vector included later. Digest is integrity check within authenticated TLS, not an authentication mechanism.

## Persistence schema proposal

Flyway migration with explicit foreign keys, NOT NULL, check constraints and indexed worker scans. Use UUID, timestamp with time zone, bigint for amounts, text for external IDs, encrypted bytea for sensitive payload. Do not add tables to DocBot's Neon database. Scope every user-facing query by owner ID. Schema names below are proposed, not applied.

| Table | Fields and invariants |
|---|---|
| owner_device | owner_id, device_id, auth_subject, generation, active, created_at; unique active device for V0; token/key material is not stored here |
| aa_connection | id, owner_id, device_id, provider, provider_consent_id (unique when assigned), status, generation, scope JSON restricted to dates/frequency/types/purpose, last_verified_at, expires_at, next_eligible_at, version, created_at; foreign owner/device; never use real bank account number |
| aa_account_alias | id, connection_id, provider_account_ref encrypted/minimized, stable keyed reference digest, masked_suffix, institution_label, currency, link_generation; unique(connection_id, provider scope digest); avoid merging on last four |
| aa_sync | id, connection_id, generation, idempotency_key, requested_from/to, provider_session_id unique when present, status, attempt count, reason_code, lease/version, due_after, timestamps; one active request for overlapping same consent; unique(connection_id,generation,idempotency_key) |
| aa_account_coverage | sync_id, alias_id, status, coverage_from/to, verified_at, row_count, rejected_count; composite unique; only advance implemented cursor on verified complete coverage/local delivery ACK |
| aa_job | id, kind, subject_id, generation, dedupe_key unique, due_at, lease_owner, lease_until, fence, attempt_count, last_error_code, state; index(state,due_at), index(lease_until) |
| aa_inbox | notification id/fingerprint unique, resource type/id, minimal status, received_at, state; no raw FI; if authenticated raw payload transiently needed use encrypted short TTL |
| aa_delivery | id, owner_id, device_id, connection_id, generation, sync_id, batch_key unique, schema_version, encrypted payload, digest, created_at, expires_at, state; index(owner_id,device_id,state,expires_at) |
| aa_ack_receipt | delivery_id unique, owner_id, device_id, digest, commit_id, counts, accepted_at, expires_at; retained briefly for idempotent replay |
| aa_idempotency | owner_id, authoritative operation, request_key unique pair, request_hash, target ID, created_at, expires_at; rejecting same-key different request |
| aa_audit | id, actor pseudonym, operation, object ID, status, trace ID, timestamp; no narration/amount/token/financial payload; bounded retention |

Use private database user with minimal permissions. Separate migration role where possible. Flyway only; no Hibernate auto-update. SQL state transitions guard generation and expected version. Job claim transaction: SELECT ... FOR UPDATE SKIP LOCKED with due_at ascending LIMIT configurable; lease increment fence; COMMIT before network I/O. Every final write verifies lease token/fence and generation. Lease renewal bounded for longer provider waits; no thread holds DB lock while making HTTP calls.

## Function-level specification

### Configuration + authentication

| Function | Input → Output | How/why |
|---|---|---|
| AaProperties.validate() | env → validated config/error | Strict sandbox host allowlist, mandatory secrets and timeouts, product ID, test preset, feature flag; fail closed at startup |
| RestClientConfig.setuClient() | properties → RestClient | TLS verification, connect/read deadlines, JSON, bounded response, no redirects, no request logging; attach token per call |
| SecurityConfig.filterChain() | configuration → filter chain | Authenticate all /api endpoints; separate webhook chain; public minimal health only. CSRF decisions per stateless bearer vs cookie route; no wildcard CORS |
| ActorResolver.fromJwt(jwt) | validated principal → Actor(owner,device) | Resolve stable subject and registered device; never accept arbitrary owner from payload |
| OwnershipGuard.connection(actor,id) | Actor,id → scoped row / 404 | Query WHERE owner_id plus device; same for jobs, delivery and mutations |
| DeviceService.register(subject,deviceProof) | principal, binding → device ID | Generate opaque ID; constrain active device; revoke invalidated session; no hardware ID collection |

### Consent lifecycle

| Function | Input → Output | Algorithm and invariants |
|---|---|---|
| ConsentController.start(dto,key,actor) | requested preset → 202 | Validate DTO and delegate to ConsentService; returns local ID immediately |
| ConsentService.startConnection(actor,preset,key) | request → connection | DB transaction: validate policy, reserve idempotency, insert NEW row, append CREATE_CONSENT job. Same key+same hash returns same ID; conflicting hash 409 |
| ConsentPolicy.buildPreset(vua,now,mockWindow) | approved fixture input → immutable request | Force DEPOSIT and SUMMARY/TRANSACTIONS, explicit consent expiry/purpose/cadence/retention, mock FIP only. No user-provided provider endpoint |
| ConsentPolicy.assertFetchAllowed(row,window,now) | row/window → allowed or typed error | Require provider state ACTIVE reverified recently, generation valid, expiry future, requested range subset, no overlapping inflight and eligible frequency |
| ConsentLifecycle.reconcile(providerId,generation) | correlation → normalized status | Get authoritative provider status outside transaction; validate ID and returned actual scope; transaction CAS state/version/generation. Terminal revocation wins. Upsert verified account refs and schedule first eligible job only once |
| ConsentLifecycle.mapStatus(providerStatus) | raw enum → internal state | PENDING/INITIATED pending; APPROVED/ACTIVE only after verified details; PAUSED/EXPIRED/REVOKED non-fetching; unknown blocked. Never mark active from redirect/webhook alone |
| ConsentReturnController.returned(state) | nonce → redirect | Verify expiry/signature and associated local row, redirect to fixed link; consume nonce; no auth/session secrets in URL |
| RevocationService.disconnect(actor,id,key) | local owned connection → pending | Lock row, generation++, block immediately, cancel queued sessions/delete deliveries, enqueue remote revoke. Idempotent. If provider denies/expired, verify terminal status and surface outcome |
| RevocationService.confirmRemote(id,generation) | revoke job → outcome | Call approved revoke endpoint; GET status; mark REVOKED only confirmed; capped retries; never unblock local gate |

### Gateway functions

| Function | Contract and rationale |
|---|---|
| SetuTokenProvider.getValidToken() | Read cached token + expiry margin; use synchronized/single-flight refresh when stale, avoid N simultaneous logins; token in memory only. For 401 invalidate once, refresh GET safely; POST reauthorization may be ambiguous, use reconciliation. |
| SetuGateway.createConsent(policy) | Serialize vendor DTO using verified schema, POST; return opaque provider ID + allowlisted review URL. Record trace ID. Never log body. |
| SetuGateway.getConsent(id) | Encode ID path; parse status/expiry/cadence/linked accounts; reject invalid identity mismatch; return typed state. |
| SetuGateway.createSession(id,window) | Use allowed range and JSON format; return provider session ID; no repeat on timeout that could have created session. |
| SetuGateway.listSessions(id) | Get provider list for ambiguous POST recovery; match time/range if present; otherwise stop and surface unknown rather than guess. |
| SetuGateway.fetchSession(id) | Parse bounded response; returns ready accounts + status and errors per account. Do not infer COMPLETE from missing payload. |
| SetuGateway.revokeConsent(id) | Provider command; local gate already enforced; GET confirm. |
| SetuErrorMapper.map(status,body) | Allowlist known error code, no raw payload; classify terminal consent/frequency vs transient upstream; capped retries. |

### Workers and sync

| Function | Contract and rationale |
|---|---|
| SyncController.request(actor,id,mode,key) | Validates ownership, invokes SyncPlanner.request, returns 202 job ID/dueAt, never blocks while fetching. |
| SyncPlanner.planWindow(connection,cursor,fixtureNow) | Intersect approved range with selected available mock time, use overlap (e.g. one prior day) to catch late postings; no empty/negative range or cursor skip; account-specific watermarks only after completeness. |
| SyncPlanner.request(...) | Atomic transaction with row lock: validate gate and rate budget, create durable sync row/job (unique intent). Duplicate taps return existing ID; no API call in DB lock. |
| SyncPlanner.tickEligible() | Periodic bounded database query for active connections due, enqueue one job per eligible budget; no polling outside active consent, no auto-renew. |
| JobLeaseService.claimBatch(worker,max,now) | SELECT FOR UPDATE SKIP LOCKED, update lease/fence, return claims; commit promptly. Multiple workers won't hold same fence. |
| JobLeaseService.complete/retry(job,fence,delay) | Compare owner/fence and state before mutate. Retry with jitter/exponential cap, provider Retry-After, max attempts; late worker write discarded. |
| CreateSessionJob.execute(claim) | Read row and policy, reconcile uncertain prior request, call provider outside transaction, persist session ID if generation/fence still current. If timeout ambiguous, no blind POST. |
| FetchSessionJob.execute(claim) | Verify consent/generation before and after fetch, decode ready FI, create stable per-account coverage + batch key, encrypt then persist immutable delivery + status atomically; if revoked discard. |
| SetuWebhookController.receive(raw,headers) | Verify authentic, parse bounds, insert event inbox unique, enqueue reconcile job in same transaction; return 2xx only after durable commit. |
| InboxProcessor.process(event) | Lookup known provider ID; no authorization from payload; trigger reconcile and idempotently mark event processed. |
| ExpirySweepJob.execute(now) | Mark expired consents locally, cancel queued work, delete expired encrypted payload/receipts, clear stale jobs/inbox; no upstream writes except explicitly requested revocations. |
| RetryPolicy.nextDelay(error,attempt,consentExpiry) | Returns bounded delay or terminal; never retry after consent expiry, known denied/revoked/frequency breach. |

### Delivery and privacy

| Function | Contract and rationale |
|---|---|
| SetuDepositDecoder.decode(rawAccount) | Validate FI shape/currency/time/ID; produce per-account observations or typed rejected rows. No floating money or full profile. |
| NormalizedObservationFactory.makeSourceKey(provider,accountScope,txn) | Stable keyed hash of provider/account/verified txn identity, independent of session. Fallback ambiguous hashes flagged for review, never silently merge separate txns. |
| DeliveryService.stage(sync,account,rows,coverage) | Validate gate, immutable payload bytes, digest, encrypted storage, bounded TTL; natural key prevents duplicate same batch even if provider retries. |
| DeliveryService.list(actor,cursor) | SELECT ready owned/device current generation, stable keyset pagination, no expired. |
| DeliveryService.get(actor,id) | Guard, verify active generation/not expired, decrypt and check digest, return exact bytes; repeatable until ACK/expiry. No raw provider payload leaked. |
| DeliveryService.ack(actor,id,digest,counts,commitId) | Lock row, ownership/generation, compare digest and accepted/rejected arithmetic, insert receipt, delete payload atomically; repeated same ACK returns receipt, different digest/commit rejects. No ACK before local commit. |
| RetentionService.purgeConnection(actor,id) | Explicit request and ownership; cancel first, delete deliveries/inbox linkage and sensitive metadata, retain only minimum legally/technically necessary event receipt; return count and state. |
| PayloadCipher.seal/open(payload,context) | AES-GCM with unique nonce/key ID; AAD includes owner,device,delivery,version; independent encryption key and rotation support, no raw key in Git. Decryption failure signals corruption and no import. |
| Redaction.safeProviderError(error) | Only allowlisted status/error/trace, no account values, VUA, token, narration or exception raw body. |

## Observability & operational limits

Actuator health publicly minimal; details internal. Metrics counts only: consent conversions, job age/lease expiry, fetch status duration, partial rate, duplicate event count, delivery ACK lag, error class. Never label with owner, VUA, full account, narration or consent/session ID (cardinality and privacy). Synthetic development limit e.g. 1 worker/2 active requests, small payload/response bounds, short timeouts; tune with measured results rather than promise hardware capacity. Docker nonroot, read-only filesystem except controlled temp storage, TLS at reverse proxy, DB TLS remotely. Free host sleeping delays jobs; state is durable, no SLA. No production changes before review.

## Decisions requiring user sign-off

Use Java/Spring, local ledger authoritative, durable Postgres queue, OIDC/test auth boundary, no production FI, short-lived broker retention, and one device for MVP. Decide auth provider and exact sandbox credentials during setup (do not place secrets in Markdown). Production FI handling explicitly outside V0.
