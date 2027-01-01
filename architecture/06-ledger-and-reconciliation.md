# 06 — Accounting correctness, normalized observations and reconciliation

## Existing invariants (source inspected at baseline)

- domain/model/Money.kt parses decimal as checked paise; LedgerPlanner.MAX_AMOUNT_MINOR = 9_000_000_000_000_000.
- domain/ledger/LedgerPlanner.kt creates exactly two nonzero entries per event, unique positions and IDs; sum must be zero; asset account debits/credits respectively increase/decrease balance.
- domain/model/Ledger.kt includes EXPENSE, INCOME, TRANSFER, CASH_WITHDRAWAL, REFUND, REVERSAL, UNKNOWN, OPENING_BALANCE. UNKNOWN uses suspense counter account, which prevents false categorization.
- data/repository/LedgerStore.kt saves in Room transactions, enforces revision, account/currency/category, archived state, transfer links, refund/reversal relationships, reanchors opening balances, validates both entries. Sms source state and ledger posting are atomic. Delete suppresses source rather than blindly forget provenance.
- SourceRecordEntity has unique(sourceType,sourceKey) and event links; existing source types MANUAL/CSV/SMS/LEGACY. TransactionHistoryRow view and TransactionDao aggregate ledger-derived amounts. Existing CSV importer specifically requires CSV source type, so cannot reuse unchanged as an AA importer.

The proposed additions must not bypass any of these rules. A bank statement is evidence of a movement, not necessarily an accounting category or financial goal.

## Policy: source identity, classification, and posting

One or more source observations may refer to one financial event. One event owns paired ledger entries. The financial data provider owns the observed cash movement; the user owns local categorization, account mapping and notes. No duplicate counting across SMS, CSV, manual and AA.

### Normalization table (deposit mock only)

| Raw evidence | Normalized field | Validation and treatment |
|---|---|---|
| FIP ID + linked account reference | opaque stable alias | scope by provider/connection/account; reference may change at new consent; do not auto-link new aliases using last-four only |
| txnId | stable source identity | namespace provider/FIP/account; reject missing/empty identity for auto-post unless a robust verified alternative exists; never rely only on amount |
| reference | optional cross-source evidence | trim/minimize; potentially reused across movements/account; not globally unique |
| transactionTimestamp | occurredAt UTC + local Date/Time | parse OffsetDateTime; preserve original zone and valueDate. Convert to Asia/Kolkata for INR UI if agreed; do not silently parse ambiguous dates |
| valueDate | valueDate date | separate settlement/value date from transaction time. Use documented source date basis, show fallback reason |
| amount | amountMinor positive Long | BigDecimal string conversion, no Float/Double, no negative/zero/overflow/NaN; two decimals exactly for INR, recoverable rejection if invalid |
| type DEBIT/CREDIT | direction cash out/in | direction alone not EXPENSE/INCOME classification |
| narration/mode | user-readable label, source evidence | trim, bound length, escape/strip controls, treat untrusted text; never execute instructions, do not send to external LLM by default |
| currentBalance | running snapshot evidence | exact minor units, can be negative for overdraft; not standalone income or expense |
| account summary current balance and timestamp | balance snapshot | freshness/status; never edit ledger total to equal snapshot without audit |
| FIP result status / covered time bounds | coverage state | complete only explicitly verified; missing account/partial/timeout never means no activity |

### Decimal conversion

`toMinorUnits(raw,currency,allowNegative)`:
- Trim and parse decimal string using BigDecimal; currency must be INR in V0.
- Set scale=2 using UNNECESSARY (no silent rounding); move decimal two places and exact long conversion.
- Check against LedgerPlanner.MAX_AMOUNT_MINOR and sign. Positive movement only; permit zero/negative for snapshot where valid.
- Examples: "125.50" → 12550; "0.01" → 1; "1.234" reject; missing/overflow reject. Do not silently use 0.
- Maintain checked sum via Math.addExact. UI displays amounts via existing formatting helpers.

### Identity and deduplication

Provider key: HMAC-SHA256(server scoped pseudonym key, versioned canonical provider/FIP/stable account reference/txnId). Server returns stable pseudonym sourceKey; never include sessionId or current date. Use clear length delimiters or structured canonical encoding to avoid concatenation collisions. Keep key stable across restarts; on reconsent alias transfer requires verified mapping and explicit reconciliation; design key rotation/migration before production. Backend batch identity = connection generation + provider session + account coverage + immutable digest; independent from transaction identity. Room unique AA sourceKey prevents double posting even if overlapping ranges arrive across distinct sessions.

No txnId: record candidate with deterministic fallback fingerprint from stable alias/date/amount/direction/reference/narration/balance plus duplicate occurrence index where vendor guarantees order; if collisions or uncertainty, stage review. Do not treat two same-value purchases on same day as duplicates. Do not auto-merge matches in overlapping sessions when provider ID changes until evidence validated. Suppressed user-deleted source keeps a pseudonymous tombstone (owner-controlled retention); never recreate on next sync. If full deletion requested clear associated tombstone as appropriate and do not automatically reconnect or reimport deleted data.

Cross-source matching rules:
1. Existing AA sourceKey attached or suppressed → skip. Update freshness/coverage metadata, not ledger money or user notes.
2. Same known source key but event unexpectedly missing → recovery/integrity alert (respect explicit suppress), not automatic creation.
3. Within same mapped account/currency, exact external bank reference + amount + direction + time (within precisely defined window) can attach only if unambiguous and not already conflicting. If any evidence missing/duplicated, return candidate review. Do not attach across different user accounts based on institution/last four.
4. Weak matches by amount/date/narration only are candidate review (e.g. two ₹100 UPI debits). Preserve both independent source observations and wait for user choice; don't quietly discard one.
5. No reliable match and validated unique ID with confirmed bank mapping → create deterministic event via ledger. Unknown debit/credit is UNKNOWN to suspense, not false expense/income. A clear rule for recognized expense/income can post accordingly with editable classification and traceable rule version; default uncertain to UNKNOWN.

### Transaction classification and examples

All figures in synthetic unit tests. For a debit of ₹100 to a known merchant: account −10000, Expenses +10000. Salary credit with confirmed salary rule: bank +3000000, Income −3000000. Unknown credit (potential transfer/refund/reimbursement): bank +20000, Suspense −20000, excluded from income totals. Unknown debit: account −20000, suspense +20000, separately displayed unknown outflow.

Transfer ₹500 bank A → B: two provider observations with related reference, amount, currency, compatible timestamps, mapped distinct accounts. Create one TRANSFER ledger event Debits B +50000, A −50000; attach both source records. If one side arrives first, post UNKNOWN to suspense or stage review, then merge using existing LedgerStore.mergeUnknownTransfer after validation. Do not create synthetic B credit before actual evidence. Avoid counting card payments and transfers as spending again. Cash withdrawal only classify CASH_WITHDRAWAL if verified bank account and clear ATM/cash movement; existing flow uses UNALLOCATED_CASH; ATM charges separately expense when distinct verified observations, never invented.

Refund/reversal: only link original event if amount, dates and currency satisfy current LedgerStore checks, no over-refunds, no mutual reversal + refund. Partial refund may link multiple events only supported by existing invariants; otherwise UNKNOWN with review. An unknown bank credit isn't a refund simply because description says REF. Loan EMI debit is cash movement, not known principal/interest split. Loan outstanding must be separately confirmed, no synthetic debt balance. Investment purchase/sale may be account transfers when both actual assets known; existing AccountKind doesn't support brokerage asset in V0, so review/UNKNOWN rather than represent all fund purchases as expenses.

## Ledger integration function contracts

| Function (proposed) | Input → output | Steps |
|---|---|---|
| LedgerStore.applyAaDelivery(delivery) | validated immutable domain batch → ApplyResult | One db.withTransaction: check device/connection/generation active, duplicate delivery ID + digest, verify local mappings; for each bounded row normalize, check source uniqueness, classify or stage. All ledger writes go through saveInternal shared planner/validation, preserve existing revisions and categories. Insert applied ID + pending ACK + coverage in same commit. Failure rolls back all financial writes/ACK. |
| LedgerStore.claimAaSource(obs,decision) | normalized source and decision → event/candidate | Atomic source uniqueness reservation; use insert with conflict handling, not check then unprotected insert. For clear source create deterministic eventId from sourceKey+namespace, create transaction via adapter, save validated entries and attach source. For review create candidate with reason, no ledger entry unless UNKNOWN policy explicitly posts. For already attached skip. |
| LedgerStore.attachAaSource(sourceId,eventId) | source + confirmed event | Validate pending source, owner local account, source amount/date/currency/identity, event exists and revision current; attach as provenance without additional money. Reject conflicts; user may confirm candidate distinct. |
| LedgerStore.confirmAaCandidate(sourceId,draft) | review choice | Re-read state + revision in Room transaction, validate account, category, amount and ledger entries; post exactly once. Preserve provenance. |
| LedgerStore.suppressAaCandidate(sourceId) | explicitly ignored source | Mark SUPPRESSED with minimized identity; no financial insert; re-fetch can't recreate; avoid deleting user manual event. |
| AaAccountMapper.map(aliasId,localAccountId) | user decision | Recheck currency, account kind BANK, not archived; save mapping only; no silent balance overwrite; use explicit merge or new account flow. |
| ReconciliationService.snapshot(alias,summary) | verified timestamp and balance | Persist balance snapshot using unique alias+timestamp/currency; store source; distinguish stale or pending; no automatic transaction generated. |
| ReconciliationService.compare(alias,asOf) | snapshot and ledger balance at same instant → mismatch | Use same cutoff inclusive rules, currency, known coverage; if no time-exact ledger balance support, show "not yet reconcilable" instead of approximate assurance. |
| OpeningBalancePlanner.propose(snapshot,completeObservations,start) | trusted balance + full movement coverage → proposed opening | For complete interval and consistent timestamp only, compute balance_at_end minus signed net movement; show to user for confirmation and use existing saveAccount/reanchor. If gaps/manual overlap/no trustworthy anchor, leave unknown. Never post opening balance equal to current balance in addition to prior imported transactions. |
| AaSyncMetrics.aggregate(...) | completed atomic batch results | Count inserted/attached/staged/rejected/suppressed/duplicate separately; no sharing raw values in telemetry. |
| AaPurgeService.plan(...) | explicit user deletion | Identify AA-only vs multi-source events; preserve manual/CSV/SMS source events, remove AA link, never orphan ledger. For AA-only records show count, user confirmation then delete whole event+balanced entries using existing semantics; handle related refunds/reversals or present conflict; update balances and coverage. |

Current saveInternal has SMS-specific optional source argument. Refactor narrowly to shared guarded source-attachment pathway (e.g., source parameter generalized with per-source validations), preserve current SMS/CSV behavior. Do not call private saveInternal from outside store or nest remote requests within Room transaction. Tests required before refactor. For staged rows, consider ACK after durable staging commit, counts indicate staged vs posted distinctly; broker then need not retain sensitive data after device persisted it.

## Net worth and spending report (V0 vs later)

- Current Vault views calculate expenses/income based on ledger event kinds and categories. Verify SQL for unknown flows, refunds/reversals, transfer exclusion and currency. Unknowns listed separately.
- Net worth = total verified assets minus total liabilities at same timestamp/currency. Do not include system suspense/equity/revenue/expense accounts or unvested equity in liquid balance.
- Current AccountKind supports BANK, CASH, WALLET, CREDIT_CARD. V0 can show linked bank balance and user-entered balances only. Display coverage caveat and timestamp; do not label as complete net worth without all debts/assets.
- Future AssetPosition/LiabilityPosition models require currency, valuations, cost basis, last valued date, source, uncertainty; no mixing rupee and dollar directly. Future RSU lots: employer, units, grant/vesting, vested/unvested, cost basis/date, quote timestamp, exchange rate. Nonbinding factual visualizations only, no execution or personalized financial advice without review.

## Edge-case matrix

- Same delivery replay twice; same source appears across two sessions/date overlap; two real same-amount transactions; same txnId across accounts; provider changes ref on renewal.
- Duplicate SMS capture and bank entry; attach existing CSV/manual source; user edited transaction; user suppressed before next sync.
- Invalid fractional rupee, null timestamp, unexpected currency, zero/overflow, negative balance not transaction amount.
- Out-of-order credit/debit, overlapping transfer pair, refund and reversal, unknown salary, partial provider response, reversed posting.
- Device process dies during ledger transaction and after commit before ACK; different digest same delivery ID; revoked while batch in flight; snapshot timestamp older than ledger data.
- All ledger aggregates remain balanced and expenses/income not inflated, source records stable and local user changes preserved. Test across v4 migration and fresh install.
