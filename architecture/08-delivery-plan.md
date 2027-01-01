# 08 — Review, learning and implementation sequence

## Review-first agreement

Piyush reads the architecture docs and agrees decisions before writing implementation. This branch is for proposals only; do not merge or change executable application code until he reviews. Use separate implementation branch(es) after approval and small PRs with tests. Main stays untouched. Keep independent design; no reuse of Rovia/Spark proprietary implementation. Each milestone must prove something that works through the real entry point, not just compile.

## Phase 0: architecture review (now)

1. Confirm bounded scope: mock DEPOSIT only, local-first ledger, backend integration broker (Java Spring Boot), one device.
2. Confirm security boundary: Setu secrets server-side, sandbox/test identity only, no billing or real bank access.
3. Confirm finance policy: explicit account mapping; deterministic source identity; safe AUTO vs REVIEW vs UNKNOWN decisions; short retention; not real-time guarantee.
4. Review existing LedgerStore, Planner, Room v4 migration, SMS/CSV flows. Agree how to extend shared ledger without duplicate posting.
5. Confirm delivery byte encoding/digest and immutable batch semantics, actor/device binding, ID/cursor scopes.
6. Choose authentication for future backend. Local fixture auth for first tests, actual OIDC before public exposure; no handrolled insecure login or credentials embedded in APK. Backend DB must be separate from existing DocBot resources.

## Phase 1: learn Spring Boot and build a narrow vertical slice (2–4 focused sessions)

- Use Spring Initializr with Java 21, stable supported Boot, Web, Validation, Spring Security, JDBC, PostgreSQL, Flyway, Actuator and Testcontainers. Learn dependency injection, Controller vs Service vs Repository, DTO validation, error responses, bean scopes and configuration. Use Maven/Gradle wrapper.
- Run local Postgres via Docker. Flyway V1 tables; Testcontainers repeatable setup. Create fake-only GET health, POST mock connections & GET connection status; test authenticated actor ownership, same idempotency key replay/different body reject.
- Android untouched: curl/Postman fixtures show repo persistence and graceful failure; no provider token necessary.
- Acceptance: create mock connection and read it back after server restart; wrong owner cannot read; schema migration CI tested, no credentials committed.

## Phase 2: Setu sandbox contract proof (2–4 sessions after setup access)

- Piyush creates/authorizes Bridge sandbox credentials via secure store; verify current API version, auth/headers, test VUA/mock FIP, data window and webhook authentication. Confirm eligibility is sandbox only.
- Implement AaGateway + fake and real adapter; token provider singleflight, typed error mapping, validated vendor URLs and schema. Unit test fake/stub.
- Wire hosted consent return, pending/approved/rejected/revoked lifecycle. First manual create session and poll GET, fetch DEPOSIT data within approved scope. Capture sanitized synthetic fixtures and compare expected schema.
- Acceptance: real Setu sandbox (not live bank) consent+fetch round-trip confirmed, notes identify any untested behavior. If credentials unavailable, fake end-to-end works independently, explicitly marked not vendor-verified.

## Phase 3: durable fetch and delivery (4–6 sessions)

- Implement owner scoped repositories, job lease fencing, idempotency, webhook inbox + authoritative provider reconciliation, per-account state and consent checks, bounded scheduler; ambiguous create reconciliation and expiry.
- Normalize mock FI to canonical delivery, encrypt at rest, digest, ACK receipt, retention sweep. Unit + PostgreSQL integration on concurrency/restart/revoke. No provider transaction inside DB lock.
- Acceptance: duplicate webhook and two workers cannot duplicate job or delivery; simulate process death and retry; partial provider data explicit; revocation stops queued/inflight deliveries.

## Phase 4: Android integration (5–8 sessions)

- Add fake AA adapter and UI first, consent explanation + link; add version-catalog networking and auth provider, deep link/Custom Tabs, feature flag. Keep manual/SMS/CSV unaffected.
- Room 4→5 migration, validated account links, source observation and delivery/ACK tables. Refactor LedgerStore narrowly to accept AA source type with validated atomic source+event posting. Tests preserve old schema, all existing flows.
- WorkManager unique retrieve+apply+ACK, mapped accounts, unknown/candidates review, transfer reconciliation, idempotent sync. Notification summary optional without financial information by default.
- Acceptance: physical phone with synthetic data: connect mock, see imported ledger records; repeated fetch no duplicates; offline/kill after commit before ACK recovers; review/attach/suppress; revoke stops updates.

## Phase 5: pitch-quality demo and verification (2–3 sessions)

- Build demo fixture with salary, purchases, transfer, refund, unknown flow, intentionally duplicate one transaction and show correct totals; mock balances vs ledger known discrepancy and as-of timestamp.
- Prove cursor/coverage, consent revocation and recovery. Record screenshots/demo using synthetic data only, no secrets or source required for public product pitch. Write baseline tests/limitations report.
- Optionally deploy sandbox broker to independently verified free infrastructure only. Use local Pi test when authorized, always-on Oracle when provisioned, or Render free with caveats, DB in separate test namespace. Don't redeploy existing DocBot or claim free hosting guaranteed.

## Developer workflow

Architecture → controlled backlog → small branch/PR → acceptance criteria reviewed → unit/integration → local physical UI validation → staging demo. Pull request template: reason, scope, decisions, schema migration and rollback, tests run/results, what not verified, privacy & billing impact. Rollback policy: never destructive migration; disable feature flag first, preserve ledger state, fix forward with migration if schema already applied. GitHub Actions compiles, tests backend/JVM, static lint/security check, Testcontainers; device tests local initially (CI emulator optional). Avoid costly resource provisioning in CI. No real Setu requests from fork PRs.

### First 4 implementation tickets after architecture approval

| Ticket | Dependencies | Definition of done |
|---|---|---|
| AA-001 Spring Boot scaffold & fake connection API | Owner approves architecture | Local boot + Flyway DB + tests; no network provider |
| AA-002 Setu contract smoke + adapter | Secure sandbox credentials/config | One documented mock consent/session flow; no production calls |
| AA-003 Room v5 and safe ledger source | Existing v4 baseline | Migration/regression/dedup tests; app local flows unaffected |
| AA-004 End-to-end sync and acknowledgement | AA-001/002/003 | Real mock provider → broker → Room fixture → ACK, crash recovery |

Time is an estimate, not promise: 3–5 weeks part-time for the narrow sandbox MVP if credentials and learning progress permit. A robust production regulated integration takes additional external approval/certification and security work, not just engineering hours. Do not block local learning on Oracle capacity or Setu onboarding.

## Suggested Rovia interview pitch

"Vault is an independent local-first Android finance app. I designed a consent-based account aggregation sandbox with a Spring Boot broker, normalized financial observations, balanced double-entry accounting, idempotent imports and safe disconnect. It demonstrates how to ingest financial data responsibly rather than simply drawing charts." Only say it is implemented after it is; only state performance/testing results you have reproduced. Rovia publicly hires for Java/Python and AWS-oriented backend/AI engineering, but we don't know their exact internal framework. Later wealth features may include personally controlled equity lots, currency-aware portfolio values, loans and tax-lot insights. Don't claim production compliance or portfolio advice. Document measured test and design tradeoffs.

## Owner review questions

- Should first iteration allow auto-post of unambiguous movements to UNKNOWN for later classification, or require review before ledger entry if economic purpose isn't known? Recommendation: autopost validated cash moves to UNKNOWN; review only exceptions.
- Confirm boundary for the first phase: V0 supports bank deposit only, no real loans/RSUs or live bank credentials.
- Are device sign-in and Android-only local ledger desired before API integration? Recommendation: existing offline flows remain available without login, sign-in only opens sandbox connections.
- Choose local test environment and later free staging. Avoid dev/test expenses; no Oracle paid fallback.
- When happy with these docs, begin AA-001, not all modules at once.
