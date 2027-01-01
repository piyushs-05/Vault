# 07 — Security, privacy, resilience, and acceptance gates

## Threat model and safeguards

| Threat | Required safeguard | Verification |
|---|---|---|
| Unregulated access / real accounts linked by mistake | Sandbox host allowlist, explicit mock FIP/test identity, sandbox-only flag on Android, fail startup if production host/credentials configuration; no live FIU claims | unit/CI blocks forbidden hosts; user-visible sandbox badge |
| Stolen Setu secret / token in APK | Backend-only secrets in runtime environment, no .env or tokens committed, short-lived cached access token, independent test configuration, rotate/revoke on exposure | scan git, APK, logs and docs with synthetic canary |
| Cross-user access/IDOR | OIDC issuer/audience/expiry/subject + owner/device check on every connection/sync/delivery/ACK | two fixture users, all routes return 404 on wrong owner |
| Spoofed/duplicate/out-of-order webhook | verified provider auth according to exact AA sandbox config; bounded raw body; unique inbox and authoritative GET; late approvals cannot reverse terminal states | invalid auth, replay, unknown ID, revoked→approved ordering |
| Stolen phone / device backup | opt-in local data, Android Keystore, local lock design; existing Room **not app-level encrypted** at baseline, no claim otherwise; encrypted private financial database before public real-data feature, network TLS and backup exclusion | device-lock and key handling tests; backup exclusion, export-review |
| Broker database leak | short-lived encrypted normalized FI bytes, key independent of auth, no bank profiles/OTP, scoped DB role; no financial raw logs | ciphertext database only, tampered ciphertext cannot import |
| Sensitive data sent to third party or LLM | No AI external processing in V0; synthetic data only, unneeded profile stripped, notification redacted, no analytics containing amount or narration | canary and logging tests; traffic inspection in controlled test |
| Stale consent or revocation race | re-verify active consent before fetching, generation fencing before persist/delivery; local disconnect immediate; remote revoke reconcile | concurrent revoke during fetch, late data and ACK |
| Incorrect financial account linking | direct user mapping, currency & identity validation, no suffix-only merge, preserve manual ledger | same suffix different banks/accounts test |
| Abuse of endpoint(s) | user/provider rate limit, max windows/rows/size, bounded job attempts and leases, no open unauthenticated write APIs | fake flood tests, 429 bounded, no extra Setu calls |
| Replay of browser redirect/deep link | signed random state, exact HTTPS App Link, TTL, one-use state, no trust of callback params | wrong state/expired/malicious host, no authentication bypass |
| Supply chain | pinned Gradle wrapper/plugins/libs, Maven/Gradle dependency verification/lock, secret scanning and vulnerability scan, nonroot image | review CI and test image; no real secrets in tests |
| Cost/retention | local or verified free test hosting, fixed max consumption and short expiry, no unbounded retry. No user data beyond consent and lawful retention. | config gates, expiry sweeper, cleanup tests |

Never test with actual PAN, bank numbers, OTP, loans or private records. The prototype only uses fictional synthetic fixtures. Do not claim legal compliance/certification; obtain expert/partner review before real-user live integration.

## Consent, deletion and data inventory

- Device: account mappings, normalized postings, review candidates, coverage, last balance snapshot, encrypted/authenticated session, pending ACK, user entered ledger. Device is accounting source of truth. Design revocation UI: stop sync immediately; offer clear retain/delete options based on applicable consent and retention rules; production policy might require deletion of previously received data. Do not assume indefinite retention.
- Broker: minimal identity subject + opaque IDs, approved scope/state, jobs, minimal audit, encrypted normalized delivery pending ACK and short receipt. Keep raw provider data in memory or temporary encrypted crash-safe inbox with expiry; no storage of full bank identifiers or unneeded profile. 24h proposed delivery TTL only if within consent data-life; sweep without relying on app. Use verified requirements for actual permitted processing/storage (dataLife is not a blanket retention permission); test deletion and expiry. Retry receipt TTL less than approved retention.
- External: vendor consent and mock data; production partner responsibilities and contracts reviewed separately. No live FI redirection using self-use AA download loopholes.

Account + app deletion: backend authenticated owner request cancels all jobs and deliveries, revokes eligible consents, deletes associated broker data and credentials per reviewed policy, shows pending vs done; local purge separately removes AA-only data or detach sources per review, never silently erase manual ledger. Retain only minimum necessary pseudonymous compliance receipt if approved. Erase expired material even if user offline. Backups of transient broker data must not retain raw payload longer than approved retention; verify restore does not resurrect revoked data. No application backup of uploaded bank data without explicit encryption/consent design.

## Test strategy — minimum acceptance suite

### 1. Pure unit tests (JUnit, Kotlin)

- Java ConsentPolicy: invalid date ranges, expired/unapproved, unknown state, scope too broad, frequency exceeded, sandbox only, fake clock boundaries.
- Setu mappers: parse mock consent responses, active vs APPROVED event, expired/revoked, partial per-account status, decimal to Long, missing/duplicate IDs, negative balance, timezones, malformed body, version contract.
- Java token provider: concurrent caller single flight, expired token renewal, one 401 recovery, no retries of ambiguous mutating POST.
- Kotlin AaDeliveryDecoder: valid bytes, digest mismatch, unknown schema, too many rows, expired/generation mismatch, absent account mapping, checked overflow.
- Kotlin AaImportClassifier and AaDeduplicator: debit/credit not always income/expense, same amount distinct transactions, transfer pair, unknown flow, exact cross-source match, user suppress, refund & reversal, unsupported currencies, test sign conventions.
- LedgerPlanner and existing tests untouched; regression all existing unit suites.

### 2. Provider contract tests (approved mock sandbox + fake adapter)

- Use WireMock or equivalent in local CI for all FIP/AA responses and webhook fixtures. No cloud tokens in PR CI. Capture sanitized synthetic fixtures from Bridge only after permission/config verified.
- Auth failure (401/403), 429 Retry-After, 5xx, timeout, connection refused, malformed JSON, stale status and unexpected fields.
- POSITIVE: create consent, pending, hosted flow mock approval, get verified active, create session and fetch fixture, confirm known synthetic row count and status, periodic second interval, revoke. No real user in mandatory tests.
- NEGATIVE: cancel browser pre-login, rejected consent, no available account, denied account, partial session, expired session, stale/out-of-order event, repeated webhook, unknown resource, revoked during fetch.
- Unknown POST timeout: prove client does not double-create; list sessions or park ambiguous operation with explicit manual reconcile. Test bounded retry and not consuming repeated consent quota.
- Verify serialized request paths and headers against current generated API docs; use a separate opt-in interactive sandbox contract suite with secrets stored securely. If not run, report contract simulation only.

### 3. PostgreSQL integration (Testcontainers, same engine version family)

- Run Flyway fresh/migrate, constraints enforced, query owner and device boundaries.
- Two concurrent workers claim batch, lease expires, first worker late completion rejected by fence.
- Duplicate idempotency keys same/different request, unique consent/session/batch records.
- Webhook inserted then job enqueue atomic; worker dies before fetch/after response, recovery; cancel while working via consent generation.
- Delivery encrypted at rest, repeat GET returns byte-identical payload/digest, ACKempotency replay, wrong digest/owner/device rejected, expiry sweeps rows.
- Partial ready sessions only stage ready account, cursor cannot claim completeness for denied/timeouts, late account progress added once.
- Fake clock to prove due/expiry/retention. DB outage causes readiness false, safe retry after restoration; no empty dashboards claiming zero.

### 4. Android migration and E2E

- Room MigrationTestHelper start v4 baseline with accounts, manual rows, CSV batch, SMS source, refund/reversal, opening balances; migrate v5, assert IDs, entries, v4 view totals unchanged, no destructive fallback. Fresh install schema matches migration.
- Android unit tests decode exact backend contract fixtures, use Hilt fake repository and WorkManager test driver.
- Compose tests open connect screen, scope consent, pending/cancel/rejected, browser return, explicit account mapping/new account, ready sync & review, disconnect/purge.
- Instrumentation: import synthetic batch twice, overlap same txns across batches, same amount different IDs, attach SMS/manual correctly, transfer matched/unmatched, user edits then sync again, partial data. Assert each event sums zero, no duplicate/source/orphan entries, exact positive/negative totals.
- Kill process after DB commit before ACK; reopen app, durable pending ACK resumes and no second posting. Kill inside transaction: rollback and safe retry.
- Airplane mode before/during/after download, expired delivery, connectivity reconnect, app upgrade, rotation, app background restrictions and physical-device OEM throttling. Unavailable network does not block manual/old ledger.
- Notification permission denied and lock-screen data hidden, no broad SMS permission introduced. Verify release flavor cannot activate sandbox credentials accidentally.
- Delete/revoke preserved manual/CSV/SMS data; review when related refund/reversal constraints prevent safe purge.

### 5. Performance and correctness

Start with 2 accounts × 500 synthetic observations, then 10 × 2000 in bounded chunks. Measure import transaction duration, UI responsiveness, memory peak, queue age, webhook ack latency. Keep no long DB locks around outbound network. Define numeric budget after measured device/server baselines; do not invent performance guarantees.

Track:
- duplicate source posting count (target 0).
- ledger imbalance (target 0).
- invalid/missing financial rows erroneously imported (target 0).
- revoked/expired consent fetches (target 0).
- unowned record disclosure (target 0).
- successful first import, duplicate delivery recovery, partial status and correct totals demonstrated.
- stale/later data is clearly labeled; last successful timestamp and uncovered range visible.
- no secret/sensitive identifiers in logs, app binary, CI artifacts or repo.

## Demo release gate

All compile/unit/regression and migration tests passes; fake-provider end-to-end proven; actual Setu mock sandbox journey verified separately; no real FI or production creds. Verify exact merge commit and architecture/test report. Before any deployment: check billing free status, namespaced independent database, TLS, secret mount, cleanup; do NOT touch DocBot's Render service or Neon schema. No production AA release until eligible regulated arrangement, Setu certification, privacy notice/permissions, account and document deletion policies, security review, per-provider coverage, DPDP/local legal review and Play Store requirements.

## References

[Setu go-live certification](https://docs.setu.co/data/account-aggregator/licenses-and-go-live/go-live), [Sahamati onboarding](https://sahamati.org.in/how-to-join-the-account-aggregator-network-to-share-and-access-financial-data/), [Google Play User Data](https://support.google.com/googleplay/android-developer/answer/10144311), [Spring Security JWT validation](https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/jwt.html).
