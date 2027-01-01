# Vault: Account Aggregator sandbox architecture

**Status:** Proposed for review; no application code changes.  
**Baseline inspected:** [Vault main at 12463f0bc66ab6a6d722490d1ad0edd06df7d018](https://github.com/piyushs-05/Vault/tree/12463f0bc66ab6a6d722490d1ad0edd06df7d018)  
**Decision owner:** Piyush. **Proposed stack:** Kotlin/Compose + Java 21/Spring Boot (owner's final choice), PostgreSQL + Setu AA Gateway sandbox.  
**Last reviewed:** 2027-01-01.

## Reading order

| Document | Decision to review |
| --- | --- |
| [01 Product scope and constraints](01-product-scope.md) | What to build and what not to ship |
| [02 System boundaries and data flow](02-system-design.md) | End-to-end architecture and reasons for each component |
| [03 Setu sandbox integration](03-setu-contract.md) | External endpoints, consent, sessions, authentication and callbacks |
| [04 Spring Boot implementation design](04-backend-design.md) | Packages, APIs, database, services and function contracts |
| [05 Android integration design](05-android-design.md) | UI, navigation, Hilt, Room, WorkManager, sync and review |
| [06 Ledger correctness and data normalization](06-ledger-and-reconciliation.md) | Deduplication, accounts, classification and financial invariants |
| [07 Privacy, security and tests](07-security-testing.md) | Threat model, failure recovery and acceptance tests |
| [08 Implementation and learning sequence](08-delivery-plan.md) | Review gates, milestones, engineering tasks and demo |

## Executive decision

Vault remains an **on-device personal-finance ledger**. A narrow Spring Boot service becomes the sandbox FIU integration boundary: it owns Setu credentials, consent lifecycle, scheduled fetches and short-lived delivery to the authenticated device. Android remains the system of record for ledger events and user corrections. This is not a live-bank integration and does not imply Vault is a licensed FIU. All samples use synthetic data. Neither the provider's AA credentials nor bank credentials should ever be collected by Vault.

The prototype demonstrates an automatic, consent-driven transaction import and refresh workflow (not a real-time payment stream), account balances and categorized/uncategorized cash flows. It should be designed so live access could later be enabled only following a legitimate regulated partnership, documented consent/retention terms and production certification. No live endpoints, real banking data, paid resources, investment execution or advisory are part of this branch.

## Architectural principles

1. One accounting ledger, several capture sources. AA must use the same validated posting engine as CSV/manual/SMS, not an independent balance table.
2. Provider integration is an adapter. The rest of the app sees a versioned Vault API and normalized observations.
3. Consent is a first-class domain object, not a checkbox. State, time range, purpose, cadence, revocation and expiry gate each fetch and delivery.
4. At-least-once delivery; exactly-once accounting effect. Never assume webhooks, networks or WorkManager run exactly once.
5. Local-first is preserved; temporary broker records expire; authenticated device ACK follows a successful Room commit.
6. No silent guesses about transfers, refunds, opening balances, liabilities or missing transactions. Review exceptional cases; distinguish freshness and completeness.
7. All architecture choices proposed, including Java/Spring Boot, are reviewable before code changes.

## Source references

Vendor docs reviewed: [Setu quickstart](https://docs.setu.co/data/account-aggregator/quickstart), [consent flow](https://docs.setu.co/data/account-aggregator/api-integration/consent-flow), [data flow](https://docs.setu.co/data/account-aggregator/api-integration/data-apis), [notifications](https://docs.setu.co/data/account-aggregator/api-integration/notifications). Regulatory background: [RBI AA Directions 2025](https://rbi.org.in/scripts/NotificationUser.aspx?Id=12936&Mode=0), [Sahamati FIU eligibility](https://sahamati.org.in/financial-information-user-fiu/), [FI types](https://sahamati.org.in/data-fi-types-available-on-aa/).

**Revisit before implementation:** exact active Setu API version and auth flow from a real Bridge sandbox configuration, webhook authentication options, mock dataset and accepted consent policy. The docs record the intended behavior and explicit unknowns, not pretend that credentials or live requests were tested.
