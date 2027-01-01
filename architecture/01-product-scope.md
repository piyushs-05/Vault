# 01 — Product scope, consent and regulatory boundary

## Problem and measurable outcome

A user who must type every payment will stop logging it. Vault already has manual entry, CSV imports and debug-only financial SMS candidates. The proposed Account Aggregator (AA) sandbox adds a repeatable, user-approved data path. The goal for V0 is: link a mock bank once, fetch available transactions and balance, import them safely, and refresh another approved date window without asking the user to enter every transaction.

**Do not confuse automatic capture with universal real-time tracking.** AA is a consent-scoped request/response mechanism. A FIP may not be live, may return delayed or partial records, or may change account link references. A user must initiate, review and approve consent first and can revoke it. No automatic execution of payments; no bank passwords, UPI PINs or OTP collection by Vault.

## V0 acceptance behaviors

1. Open a separate "Connected accounts (Sandbox)" screen showing what Vault will ask for, what it stores, and how to disconnect. The existing app works without connecting.
2. User starts mock consent, follows Setu-hosted approval journey, and returns. Pending, rejected, paused, expired, revoked and unknown statuses are meaningful.
3. On approval and re-verification, broker requests data for a bounded mock DEPOSIT interval. For the initial documented Setu mock fixtures, Jan–Jun 2021 sample windows may be required. Choose a date window from the configured test fixture, not today's date blindly.
4. User maps a new external account to an existing local account or creates one. Masked account suffix alone is not identity proof.
5. App automatically imports new unambiguous observations into the existing accounting engine; uncertain cross-source duplicates/classification are presented for review. No requirement to review every ordinary purchase. The user may correct categorization after import.
6. Subsequent refresh within approved range and frequency only imports genuinely new observations. Duplicate webhooks, responses, taps and process death do not inflate expenses or net worth.
7. Dashboard reports bank balance as-of timestamp, confirmed income/expenses, unknown movements and data freshness separately. Imported transfer pairs are not income or expenses.
8. Disconnect stops all new fetch/delivery immediately, attempts provider revocation, and offers explicit deletion of imported data according to data retention obligations. Other manually entered transactions remain untouched.
9. Tests prove the flow with deterministic synthetic payloads and the actual Setu mock FIP once sandbox credentials exist. Demo is clearly labeled as synthetic.

## Scope and limits

| V0 | Later, with separate review |
|---|---|
| Mock current/savings account transactions and summary | FD/RD, Indian equity/mutual fund schemas |
| Consent-aware historical and periodic fetch | Multiple providers and institution coverage testing |
| Local Room ledger, review, existing spending views | Actual net-worth asset/loan/investment modules |
| Basic bank-balance freshness and import diagnostics | Currency conversion, RSU vesting, portfolio concentrations |
| Privacy-preserving Android notification for new records | Optional richer financial AI explanations grounded in calculated totals |
| Staging backend on local/dev infrastructure | Live regulated FIU arrangement and certification |

Loan repayments may be visible as bank debits; the amount of outstanding principal, interest breakdown, sanctioned balance or credit score is NOT guaranteed by a bank deposit transaction. Do not infer debt balances from MEMO strings. For later loans add explicit liability records, amortization calculation and user-supplied statement reconciliation. US RSUs are not guaranteed to be exposed by Indian AA data. User supplied brokerage data or an authorized partner can support future RSU tracking. Comparisons to Rovia should emphasize engineering, not a claim of being a licensed wealth adviser.

## Compliance boundary

RBI AA Directions 2025 and Sahamati rules distinguish a regulated FIU, an AA, a FIP and technology partners. User permission does not itself make an unregulated app eligible to directly receive production bank data. This prototype uses mock FI, not real customers, and makes no claim of being authorized. A licensed partner may engage a TSP under a properly reviewed arrangement; this is not a licence rental or pass-through loophole. Confirm purpose/data life and deletion requirements in the partner agreements before any production enablement. Do not use AA customer self-use consent (CT019) to automate transfer to Vault; the self-use template has separate viewing, download and sharing safeguards.

Google Play SMS-based money management is a possible exception subject to review; Vault's current release variant intentionally disables SMS. Keep this unchanged during AA work. Never use notification access to bypass permission rules. If SMS is later published, request only the necessary permission, disclosure, revocation, and strictly scoped on-device processing. Data Safety and financial-feature declarations must accurately describe actual behavior.

References: [RBI 2025](https://rbi.org.in/scripts/NotificationUser.aspx?Id=12936&Mode=0), [Sahamati FIU onboarding](https://sahamati.org.in/financial-information-user-fiu/), [Sahamati CT019](https://sahamati.org.in/aa-fair-use-template-library/ct019-self-use-consent-on-aa-apps/), [Setu sandbox](https://docs.setu.co/data/account-aggregator/quickstart), [Google Play SMS exception](https://support.google.com/googleplay/android-developer/answer/10208820).

## UX tradeoffs and decisions to approve

- **Automatic but accurate:** Auto-post only validated, clear mapped observations. New candidate notifications are summaries with optional review, not an approval prompt for every debit. A debit or credit proves a cash movement, not its economic purpose; an unknown movement goes through suspense, not fabricated income/expense.
- **Offline:** All prior local records remain accessible; backend queues deliveries within short expiry, app shows last successful sync.
- **Privacy:** No customer document profile (PAN, nominee, address, DOB) requested in V0 unless Setu mock consent requires it; discard unneeded fields server side.
- **Cost:** Use local Docker/approved free resources only; no paid API calls or cloud upgrades.
- **Pitch:** A truthful demo built from mock data, a test report, and an architecture diagram are more valuable than presenting speculative live integration as already done.

Open decisions: should the first iteration auto-create a new unmapped account after user confirms link or always offer mapping? What retention window is comfortable for synthetic backend delivery? How should imported records be marked when consent is revoked? Default: mapping explicitly approved, short 24-hour delivery TTL (clamped by configured data life), and clear user-controlled purging.
