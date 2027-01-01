# 05 — Android integration: Kotlin, Room and WorkManager

## Current repo and design boundary

The current Android architecture in com.piyush.vault is a single app module with data/domain/presentation packages, Hilt injection, Room v4, Kotlin coroutines/Flow and WorkManager. Screens and routes are defined in presentation/navigation/VaultApp.kt and VaultRoutes.kt. Current CSV import builds transactions and uses SaveCsvImportUseCase → RoomTransactionRepository → LedgerStore.importBatch; SMS uses SmsCoordinator → LedgerStore.acceptSms/attachSms. Both are useful patterns, but do not pass AA records through SMS/CSV-specific APIs. Existing release disables SMS capture. Keep it disabled and do not broaden permissions.

AA integration should fit these boundaries rather than replace ledger, account, CSV or manual flows. Add a backend API interface and adapter; do not add Setu SDK secrets in APK.

## Proposed files and responsibilities

~~~text
vault_android/app/src/main/java/com/piyush/vault/
  domain/model/aa/
    AaConnection.kt
    ExternalAccount.kt
    AaObservation.kt
    AaDelivery.kt
    AaImportDecision.kt
    AaSyncStatus.kt
  domain/repository/AaRepository.kt
  domain/usecase/aa/
    ConnectAaUseCase.kt
    ObserveAaConnectionsUseCase.kt
    RefreshConsentUseCase.kt
    MapExternalAccountUseCase.kt
    SyncAaUseCase.kt
    ReviewAaCandidateUseCase.kt
    DisconnectAaUseCase.kt
    DeleteAaDataUseCase.kt
  data/aa/api/
    VaultAaApi.kt
    VaultAaDto.kt
    VaultAaErrorMapper.kt
    DeviceAuthProvider.kt
  data/aa/repository/RoomAaRepository.kt
  data/aa/mapping/
    AaDeliveryDecoder.kt
    AaImportClassifier.kt
    AaDeduplicator.kt
    AaAccountMapper.kt
  data/aa/sync/
    AaSyncCoordinator.kt
    AaSyncScheduler.kt
    AaSyncWorker.kt
    AaAckWorker.kt
    AaRetainCleanupWorker.kt
  data/local/entity/AaEntities.kt
  data/local/dao/AaDao.kt
  data/local/migration/AaSchemaV5.kt
  presentation/aa/
    ConnectedAccountsScreen.kt
    AaConsentScreen.kt
    AaAccountMappingScreen.kt
    AaReviewInboxScreen.kt
    AaConnectionDetailScreen.kt
    AaViewModel.kt
    AaUiState.kt
  di/AaModule.kt
~~~

First create a local fake adapter and demonstrate without external service. HTTP implementation uses a version-catalog pinned networking stack (e.g. Retrofit/OkHttp + Kotlinx serialization or equivalent selected at setup), HTTPS in release, timeout, no body logging, no credentials in build config or code. Kotlin compile target compatibility checked against existing Java 17 Android configuration; backend Java 21 independently deployable.

## Models (proposed contracts)

- AaConnection: localId UUID, backendConnectionId opaque, status, source=SETU_SANDBOX, consentGeneration, expiresAt, nextSyncAt, lastSyncedAt, latestFailureCode, syncEnabled, createdAt. Do not store OTP/bank password.
- ExternalAccount: aliasId opaque from broker, connectionId, masked label, currency, mappingState, mappedLocalAccountId nullable, lastBalanceSnapshot timestamp+minor amount, lastCoverage metadata. Alias-to-account mapping is explicit.
- AaObservation: stable sourceKey, aliasId, amountMinor positive Long, direction, currency, bank timestamp, valueDate optional, narration trimmed, mode, externalReference optional minimized, balanceAfterMinor nullable, confidence/mapping/validation flags, source observed timestamp. No raw provider account/profile.
- AaDelivery: immutable ID, connection generation, schemaVersion, hash, expiry, list of account coverage + observations. Size/count bounded; parse exact wire representation from backend.
- AaImportDecision: POST_CLEAR, ATTACH_EXISTING, NEEDS_REVIEW, ALREADY_PROCESSED, SUPPRESSED, REJECTED_INVALID. Each decision includes safe reasonCode not raw bank data.
- AaSyncStatus: WaitingConsent, SyncDue, WaitingProvider, Partial, ReadyToApply, AppliedAwaitingAck, UpToDate, Stale, Paused, Revoked, Expired, NeedsReview, Failure. Distinguish no transactions from no data.

## Room v4 → v5 proposal

Add tables without dropping current ledger. Existing `VaultDatabase.kt` declares v4 and uses Room schema export; `DatabaseModule.kt` currently registers existing migrations. Add Migration(4,5), register explicitly, export v5 schema, migration instrumentation test using actual v4 schema fixture. Never use destructive fallback.

| New table | Keys and important fields |
|---|---|
| aa_connections | local PK, backend ID unique, provider, generation, status, expiresAt, updatedAt, enabled |
| aa_account_links | alias PK, connection FK, mapped account FK nullable, currency, state, masked label, freshness |
| aa_observations | sourceKey PK or composite type/account scope, alias FK, state, linkedEventId nullable, amount/date/direction/reference (minimized), first/last observed timestamps; indexes state and alias; retain only required fields |
| aa_applied_deliveries | deliveryId unique, connection/generation, digest, committedAt, applied/rejected counters, commitId |
| aa_pending_acks | deliveryId unique FK, digest, commitId, retryAfter, attempt; insert in same transaction as applied record |
| aa_coverage | alias+window key, provider status, last verified/committed timestamp |
| aa_balance_snapshots | alias+asOf unique, amountMinor, currency, source provenance; not ledger events |

Add `AA` as TransactionSource and `AA_LINKED` (or equivalent) AccountOrigin only after auditing every exhaustive Kotlin when, converters, schema, filters, CSV export/import, UI labels and tests for enum additions. Existing Room enums are converted using their persisted string values; changing enums requires checked migration/compatibility. Migration must preserve all v4 records/IDs. If AA-specific metadata should not burden SourceRecordEntity, separate AaObservationEntity linking to shared source_records/event IDs. Use foreign key policies that preserve manual history; explicit unlink/purge workflow, not cascading financial deletion.

## User flow and UI state

More → Connected accounts (Sandbox badge), independent of SMS; Add bank → consent explanation + scope (mock data, range, periodicity, retention, disconnect) → launch browser via Chrome Custom Tabs/verified App Link → returning shows "checking approval" until backend validated. No WebView credential interception. Pending shows resume link or cancel; rejected explains no data; expired/revoked shows reauthorize (starts new consent only when user chooses). After active, display discovered linked mock accounts, map each manually once or create BANK account; do not overwrite user-created alias/balance without confirmation.

Connection detail includes last successful sync and per-account success/partial/failed, new records, review count, sync button respecting eligibility, consent expiry, disconnect/purge options. The existing Accounts/Transaction History/Period Summary screens observe shared ledger Flow, no duplicated AA expenses panel. Snapshot separate from ledger-calculated balance and show reconciliation discrepancy rather than hide it.

Review inbox is for ambiguity (duplicate, conflicting transfer, unrecognized currency/date/account, suspicious/missing ID or classification). User can attach to existing event, confirm new accounting event or suppress. After import, optionally show aggregate notification "3 new transactions, 1 needs review"; lock-screen hides values by default and honors permission. No automatic per-transaction popups or full financial history in notifications.

## Function-level contracts

| Function | Input/output | Behavior |
|---|---|---|
| VaultAaApi.createConnection(dto,key) | preset/test VUA → backend ID/status | Authenticated POST. No Setu credentials. Generate and persist idempotency key before call; re-use across retry. |
| VaultAaApi.getConnection(id) | opaque ID → current state | Maps safe errors; verifies schema/version; no provider direct call. |
| VaultAaApi.refreshStatus(id,key) | connection → 202 | User return/explicit refresh schedules authoritative GET; not approval by itself. |
| VaultAaApi.requestSync(id,key) | connection → syncId | Backend enforces consent/cadence; no blind repeated POST. |
| VaultAaApi.listDeliveries(cursor) | owner/device page | Bounded list; no global IDs enumerated. |
| VaultAaApi.getDelivery(id) | immutable bytes | Validate content type/size, TLS, expiry, version/digest; no logs; abort on invalid. |
| VaultAaApi.ackDelivery(id,digest,commitId,counts) | typed receipt | Retry only same ACK; 409 stops and surfaces diagnostic, 410 may require reconciling expiration. |
| VaultAaApi.disconnect(id,key) | → revoke pending | Immediately disable local work before remote request; retry durable backend revocation. |
| DeviceAuthProvider.token() | authenticated session → access token | OIDC flow/system browser chosen at implementation; encrypted Android Keystore-backed token handling; refresh once on 401; never custom login password retention. |
| AaDeliveryDecoder.decode(bytes,expectedDigest,now) | validated batch → model | Verify immutable bytes SHA-256, expected schema, no overflow, valid enums, owner-bound connection/generation, max rows. Error prevents posting. |
| AaAccountMapper.propose(alias,localAccounts) | candidates | Compare explicit institution/currency/suffix for suggestions only; never auto-map from suffix alone. |
| MapExternalAccountUseCase.invoke(alias,accountId/create) | user confirmation → link | Validate BANK, currency, nonarchived, no ambiguity, local FK; single transaction. Mark mappings per alias/generation, retain manual account history. |
| RoomAaRepository.observeConnections() | → Flow | Map Room rows and coverage to domain; no network inside Flow collector. |
| RoomAaRepository.applyDelivery(delivery) | atomic result | Validate generation/status/expiry and mappings; call AA import engine inside shared transaction, insert applied delivery + pending ACK; replay same digest returns existing commit record. |
| AaImportClassifier.classify(obs,context) | → decision | Pure deterministic amount/date/account/known ledger rules; cannot decide merchant/income from direction alone, use explicit unknown; category edits user-owned. |
| AaDeduplicator.match(obs,index) | → exact/candidate/no match | Stable provider ID first, then cross-source fingerprint confidence; only exact proven ID attaches automatically; ambiguity review. |
| ReviewAaCandidateUseCase.confirm/attach/suppress(...) | user choice → atomic ledger state | Re-validate source state under transaction, create/attach/suppress same shared ledger source; repeated taps no duplicate. |
| AaViewModel.connect() | UI intent | Disable duplicate button while creating; drives UiState, navigate only after validated review URL. |
| AaViewModel.onConsentReturn() | link | Check opaque nonce/current connection, enqueue refresh; no state trust from URL. |
| AaViewModel.syncNow() | selected active connection | Dispatch unique WorkManager request, show dueAfter/stale state; not a force override. |
| AaViewModel.disconnect() | explicit confirm | Cancel scheduler, increment local generation/tombstone, invoke backend disconnect, optional purge screen. |
| AaSyncScheduler.enqueue(connectionId) | → unique work | Existing process may die; unique names by connection+generation, network-connected constraint, bounded backoff. Prevent competing loops; no foreground service needed for ordinary short requests. |
| AaSyncWorker.doWork() | WorkManager context | Check enabled/generation and network; list deliveries, fetch one/page bounded, verify, atomically import or stage review, enqueue ACK. Retry only typed transient. Local data always usable. |
| AaAckWorker.doWork() | pending ACK | Send stored ID/digest/commit counts; success mark receipt/remove pending in Room. If revoked/expired, mark stale and reconcile policy, not duplicate post. |
| AaRetainCleanupWorker.doWork() | clock | Remove expired unposted staging/sensitive raw fields per policy; never delete unrelated manual events; respect explicit disconnect lifecycle. |

## Concurrency and lifecycle

WorkManager is opportunistic periodic orchestration, not exact-time alarm. Backend is sole periodic Setu fetch scheduler; Android workers retrieve available batches, not create competing provider sessions. In V0 use app foreground sync and WorkManager eligible interval. Offline app catches up after reconnection as long as delivery TTL remains valid. A worker may be killed any line; changes inside Room transaction either commit all or rollback. ACK is separate network step only after DB confirms. No blocking network calls on main thread, IO dispatcher, bounded batch sizes (start 200 records per staged batch, test). Database transaction stateless; no remote request inside transaction. User sync/review/manual edits use revision checks already in LedgerStore.

## Release posture

Sandbox feature behind build variant/flavor or explicit test-only configuration (different application ID if needed); real production default disabled. Existing app continues no sign-in/AA if disabled. No changes to Play approval-sensitive SMS manifest. Instrumentation for Android process death/local Room v4→v5 preserved rows, app links, token expiry, notification privacy, lost network/rotation. Verify on physical phone before claiming background reliability.
