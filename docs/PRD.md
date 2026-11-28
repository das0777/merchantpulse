# MERCHANTPULSE — Product Requirements Document (PRD)

**Document status:** Implementation baseline
**Version:** 2.0
**Prepared:** 27 November 2026
**Product:** MERCHANTPULSE
**Product type:** Embedded Shopify app that reconciles Shopify orders against payments received in Stripe
**Primary audience:** Implementation agent (Claude Code / Codex), product owner, engineers, QA
**Companion document:** `ARCHITECTURE.md`

---

## Changes from v1.0

v1.0 described a general operations dashboard (sales KPIs, orders, payments, marketing attribution). Most of that already exists in Shopify Admin and Shopify Analytics, so it gave merchants little reason to install the app.

v2.0 narrows the product to one problem Shopify does not solve: **checking that orders marked "paid" in Shopify were actually paid in Stripe, and that every Stripe payment belongs to an order.**

| Area | v1.0 | v2.0 |
|---|---|---|
| Positioning | Operations and intelligence dashboard | Shopify ↔ Stripe payment reconciliation |
| Home screen | General sales KPIs | Reconciliation exceptions queue |
| Orders, Payments | Standalone features | Supporting evidence for reconciliation |
| Sales KPIs (AOV, gross sales…) | P0 | Removed (Shopify Analytics covers them) |
| Marketing, UTM, GA4, Meta | P0/P1 | Deferred, out of v1 (Appendix B) |
| Products sync | P0 | Removed (not needed for reconciliation) |
| Customer data | Minimised | **Not stored at all** |
| Python service | General KPIs | Reconciliation reporting and exposure analytics |
| Integration health, webhook log | Merchant feature | Kept, as trust and support tooling |

---

## 0. Instructions to the implementation agent

Treat this PRD and `ARCHITECTURE.md` as the product and engineering source of truth. Read both completely before changing code.

Build a working application, not a mockup. Do not claim an integration is complete when it is represented by fixtures. Use clearly labelled demo data only where a real account, credential or approval is unavailable.

Work in a continuous loop:

1. Inspect the repository and runtime environment.
2. Read both specifications; record contradictions or missing decisions in `docs/DECISIONS.md`.
3. Implement one vertical slice at a time.
4. Run formatting, linting, type checks, unit, integration and relevant end-to-end tests.
5. Diagnose failures from evidence; fix root causes rather than weakening tests.
6. Update migrations, docs, `.env.example` and tests with every material change.
7. Maintain `docs/IMPLEMENTATION_STATUS.md` with completed work, commands run, results, limitations and next tasks.
8. Continue until all achievable acceptance criteria are met or a genuine external blocker is documented.

Do not:
- fabricate API responses, credentials, test results, screenshots or deployment success;
- commit secrets, real merchant data or access tokens;
- silently replace a real integration with mock data;
- broaden Shopify scopes or Stripe key permissions without documenting the need;
- swallow exceptions or return success for failed operations;
- delete or weaken a test to make the build green;
- perform destructive database or cloud actions without explicit authorisation;
- hardcode provider API versions in more than one place;
- use the Shopify REST Admin API for new functionality;
- put provider secrets or Shopify access tokens in browser code;
- **automatically link a payment to an order on amount, email or time alone.**

If a decision is genuinely blocked, record the question, options, recommendation and impact in `docs/DECISIONS.md`, choose the safest reversible default and continue with independent work.

---

## 1. Product summary

MERCHANTPULSE is an embedded Shopify app for merchants who sell through Shopify but collect some payments **outside Shopify checkout** using Stripe (invoices, payment links, deposits, phone and wholesale orders).

Those orders reach Shopify because a person creates them manually and clicks **"Mark as paid"**. Shopify does not check whether the money arrived. Stripe does not know which Shopify order a payment was for. Nothing compares the two.

MERCHANTPULSE connects to both, links payments to orders using explicit evidence, continuously checks that the two systems agree, and shows the merchant a short list of problems with the evidence behind each one.

### 1.1 Vision

No order is shipped on a payment that never arrived, and no payment sits in Stripe without an order.

### 1.2 Promise

"Know which Shopify orders are really paid — and why, when they aren't."

### 1.3 Product principles

1. **Never guess.** A wrong automatic match is worse than no match. Weak evidence produces a suggestion for a person to confirm, never a link.
2. **Show the evidence.** Every match and every problem explains what was compared and why.
3. **Show freshness.** Every view states when each source was last updated; a problem may simply be data that hasn't arrived yet.
4. **Exceptions, not dashboards.** The home screen answers "what needs my attention?", not "how are sales?".
5. **Compare like with like.** Compare what Shopify records as received with what Stripe actually received, in the same currency, never order totals against payment totals blindly.
6. **Secure by default.** Least privilege, tenant isolation, server-side secrets, no customer personal data.
7. **Graceful degradation.** If Stripe, Shopify sync or the analytics service is down, the rest keeps working and the affected parts say so.
8. **Buildable scope.** Modular monolith plus one bounded Python reporting service.

---

## 2. Problem statement

### 2.1 Example

A furniture maker sells chairs through Shopify checkout. They also:
- send a café a **Stripe invoice** for 20 chairs;
- take a 50% **deposit** for a custom table through a **Stripe payment link**;
- take a phone order and send a Stripe link over WhatsApp.

For each, they create the order in Shopify by hand and mark it paid, so the workshop knows what to build and ship.

### 2.2 What goes wrong

| # | Situation | Consequence |
|---|---|---|
| 1 | Order marked paid in Shopify; the Stripe invoice was never paid | Goods shipped without payment |
| 2 | Stripe received a payment; no Shopify order was created | Customer paid and nothing is made or shipped |
| 3 | Shopify records 40,000; Stripe received 35,000 | Silent shortfall |
| 4 | Refunded in Stripe; Shopify order still paid and unfulfilled | Item shipped after the money was returned |
| 5 | Order cancelled in Shopify; Stripe payment never refunded | Customer charged for a cancelled order |
| 6 | Customer paid the same invoice twice | Overcharge nobody notices |
| 7 | Payment taken in a different currency than the order | Totals don't line up; hard to spot by eye |

### 2.3 How merchants handle it today

Export Stripe payments, export Shopify orders, match them by hand in a spreadsheet, weekly or monthly. It is slow, error-prone, and finds problems after the damage is done.

### 2.4 Why existing tools don't solve it

- Shopify reports on payments taken through Shopify's own checkout and gateways. A manual "Mark as paid" is just a recorded claim; Shopify cannot see the merchant's separate Stripe account.
- Stripe reports on Stripe payments and knows nothing about Shopify orders.
- Shopify Flow can react to Shopify events but cannot compare against an external Stripe account.

---

## 3. Target users

### 3.1 Who this is for

Shopify merchants who collect **some** payments in a Stripe account outside Shopify checkout, for example:
- wholesale / B2B orders paid by Stripe invoice;
- made-to-order or custom work with deposits and balance payments;
- phone, email, WhatsApp or event sales paid by Stripe payment link;
- a second sales channel that charges through Stripe while fulfilment is managed in Shopify.

### 3.2 Who this is not for

- Merchants who take every payment through Shopify checkout. The app detects this and says it has nothing to reconcile.
- Merchants needing accounting-grade bookkeeping, payout or bank reconciliation.

### 3.3 Personas

**Owner / founder.** Wants to know, without opening Stripe and a spreadsheet, whether anything marked paid isn't, and whether any money is sitting unclaimed.
- "Is any order marked paid that hasn't really been paid?"
- "Did anyone pay me that I haven't created an order for?"
- "Is it safe to ship this order?"

**Operations / fulfilment manager.** Needs to know which orders must not be shipped yet, and to clear the exception queue daily.

**Bookkeeper / finance helper.** Needs a monthly reconciliation report showing matched totals and unresolved differences, with evidence.

**Agency / support operator.** Supports several stores. Needs integration health, delivery logs and correlation IDs to explain an issue, and must never see another store's data.

---

## 4. Goals, non-goals and success measures

### 4.1 Goals

- **G1.** Install and authenticate on a Shopify development store.
- **G2.** Keep a local copy of in-scope Shopify orders and their payment transactions, current via sync and webhooks.
- **G3.** Connect a Stripe test-mode account and keep a local copy of its invoices, payments and refunds, current via backfill and signed webhooks.
- **G4.** Link payments to orders only through explicit, auditable evidence.
- **G5.** Continuously detect and explain every mismatch defined in Section 8.
- **G6.** Let a person confirm, reject, link, unlink, ignore and resolve, with a full audit trail.
- **G7.** Show the merchant a prioritised exceptions queue, with how much money is at risk.
- **G8.** Show source freshness and integration health so the merchant knows whether to trust the result.
- **G9.** Produce a reconciliation report for a chosen period, exportable to CSV.
- **G10.** Provide a credible demo, technical documentation and merchant onboarding guide.

### 4.2 Non-goals for v1

- Replacing Shopify Admin, Shopify Analytics, an ERP or an accounting ledger.
- General sales analytics (gross sales, AOV, conversion). Shopify already provides these.
- Reconciling Shopify Payments or other Shopify checkout gateways. Those orders are shown as "not in scope".
- Bank-statement or Stripe-payout reconciliation.
- Processing, storing or transmitting card data.
- Initiating payments, refunds or captures; changing Stripe or Shopify data. (v1 is read-only against both providers.)
- Live-mode Stripe. v1 accepts test-mode keys only.
- Stripe Connect OAuth onboarding (v1 uses a merchant-supplied restricted key).
- Marketing attribution, UTM tracking, GA4 or Meta Ads (Appendix B).
- Storing customer names, emails, addresses or phone numbers.
- Public App Store listing, merchant billing or AI recommendations.

### 4.3 Success measures

| Measure | Target | Definition |
|---|---|---|
| Installation | Succeeds | App installs on a dev store and the home screen loads |
| Stripe connection | Succeeds | Test-mode key validated, webhook verified, backfill completes |
| Detection correctness | 100% of demo scenarios | Every Section 16 scenario produces the expected case and no other |
| False automatic links | 0 | No link created from amount, email or time alone, in any test |
| Duplicate safety | 100% in tests | Repeated deliveries never duplicate links, cases or amounts |
| Tenant isolation | 100% in tests | No store can read or affect another store's records |
| Detection latency | Under 1 minute after grace period, locally | From the triggering event to the case appearing |
| Webhook acknowledgement | p95 under 1 second locally | Verify and durably record before responding |
| Freshness visibility | Always | Last successful update per source is shown on every screen |
| Test quality | Green in CI | Unit, integration and end-to-end suites pass |
| Documentation | Complete | Setup, architecture, integrations, troubleshooting, limitations |

These are engineering goals for a demo, not a service-level guarantee.

---

## 5. Core concepts

The UI, code, docs and tests must use these terms consistently.

| Term | Meaning |
|---|---|
| **In-scope order** | A Shopify order with at least one successful payment transaction recorded through a manual or custom payment method the merchant has designated as "paid via Stripe" (default: Shopify's manual method), **or** an order referenced by any Stripe object. Orders paid only through Shopify checkout gateways are *not in scope*. |
| **Recorded received** | For an in-scope order: successful sale/capture transactions on designated methods, minus successful refund transactions on those methods, in the transaction currency. What Shopify *claims* was received. |
| **Verified received** | For linked Stripe payments: amount captured minus amount refunded, in the charge currency. What Stripe *confirms* was received. |
| **Order reference** | A value in a Stripe object that identifies a Shopify order, e.g. metadata `shopify_order = "#1042"`. |
| **Link** | A recorded association between one Shopify order and one Stripe payment, with method, evidence and who/what created it. An order may have several links (deposit + balance). |
| **Suggestion** | A possible link from weaker evidence. It has no effect on reconciliation until a person confirms it. |
| **Case** | One detected problem (Section 8) about a specific order and/or payment, with status, severity, amount at risk and evidence. |
| **Grace period** | Time allowed for the other system to catch up before a "missing" case opens. Avoids false alarms when an order is created a few minutes before the payment arrives. |
| **Amount at risk** | The money a case concerns, in its own currency (e.g. the recorded amount for a paid-without-payment case). |

---

## 6. Release plan

### Release 0 — Foundation
Repository, Shopify React Router template on PostgreSQL, Redis, migrations, health checks, structured logging, CI, `.env.example`, setup guide.
**Exit:** A developer can clone, configure secrets, start dependencies, migrate and run the app and worker.

### Release 1 — Shopify orders
Auth and session storage, store tenant lifecycle, minimum scopes, bounded order + transaction sync with checkpoints, in-scope classification, Orders screen.
**Exit:** A dev store installs the app; in-scope orders with their recorded amounts are visible; uninstall applies the retention policy.

### Release 2 — Shopify event pipeline
Webhook subscriptions, verified durable inbox, queue processing, canonical re-fetch, idempotency, retry and dead-letter, periodic catch-up sync, Activity screen.
**Exit:** Duplicate, delayed and out-of-order deliveries never corrupt order state; failures are visible and retryable.

### Release 3 — Stripe connection
Restricted test-mode key entry and validation, encrypted storage, per-connection webhook endpoint, signed event ingestion, bounded backfill, Payments screen.
**Exit:** Stripe invoices, payments and refunds appear locally; no card data stored; live keys rejected.

### Release 4 — Matching and reconciliation (the core)
Reference extraction, strong auto-links, suggestions, manual link/unlink, reconciliation engine, cases with lifecycle, grace periods, Reconciliation home screen, case detail, audit trail.
**Exit:** Every Section 16 scenario produces exactly its expected result; no false automatic link exists.

### Release 5 — Reporting and polish
Python reporting service (exposure summary, aging, period report, CSV), Integrations screen, empty/loading/stale/error states, accessibility.
**Exit:** A merchant can complete all journeys in Section 9 without developer help.

### Release 6 — Hardening and portfolio readiness
Threat-model review, tenant-isolation and outage tests, audit coverage, Docker deployment config, ADRs, demo seed scripts, demo script, case study.
**Exit:** Section 17 checklist passes; limitations are documented.

---

## 7. Functional requirements

Priority: **P0** required for a credible v1; **P1** important; **P2** optional.

### 7.1 Installation, authentication and store management

- **FR-001 (P0):** Use Shopify's maintained React Router app template and its authentication libraries. Do not implement OAuth manually.
- **FR-002 (P0):** Identify the shop only from verified Shopify session context, never from a browser-supplied identifier.
- **FR-003 (P0):** Persist sessions with a supported PostgreSQL-backed session storage adapter.
- **FR-004 (P0):** Every request and background job that touches store data resolves and enforces the store context.
- **FR-005 (P0):** Request only the scopes v1 needs. Expected: read access to orders (including transactions). Do **not** request customer or product scopes. Verify exact scope names and protected-customer-data requirements against current Shopify docs and record them in `docs/SHOPIFY_SETUP.md`.
- **FR-006 (P0):** On uninstall: invalidate sessions, disable the Stripe connection, delete stored Stripe secrets, mark the store uninstalled, and delete store data according to the documented retention policy (including Shopify's mandatory shop data erasure request).
- **FR-007 (P1):** Settings shows connected shop domain, store timezone, install status and connection status.

### 7.2 Shopify order synchronisation

- **FR-010 (P0):** Use the GraphQL Admin API with one centrally pinned, currently supported API version.
- **FR-011 (P0):** Sync orders with cursor pagination, respecting cost and throttle metadata.
- **FR-012 (P0):** The initial sync is bounded by a configurable window (default 60 days, the default Shopify order access window) and persists a checkpoint after each committed page.
- **FR-013 (P0):** Syncs are restartable and idempotent; re-running updates rather than duplicates.
- **FR-014 (P0):** For each order, store only: IDs and name, created/updated/cancelled/closed timestamps, financial and fulfilment status, currency (shop and presentment), totals, payment method names, test flag, line-item summary (title, quantity, price, SKU), and payment transactions (gateway, kind, status, amount, currency, processed time, manual-method flag). **No customer fields.**
- **FR-015 (P0):** Classify each order as in scope or not per Section 5 and recompute when transactions or settings change.
- **FR-016 (P0):** Persist IDs as strings, money as decimals with currency, timestamps as UTC; keep store timezone for display and date grouping.
- **FR-017 (P0):** A periodic catch-up sync (default every 30 minutes) re-reads recently updated orders to recover missed webhooks.
- **FR-018 (P1):** "Sync now" with progress and result.
- **FR-019 (P1):** Sync errors carry a safe message, correlation ID and retryability class.

### 7.3 Shopify webhooks

- **FR-020 (P0):** Subscribe only to required topics. Candidates: `orders/create`, `orders/updated`, `orders/cancelled`, `orders/paid`, `order_transactions/create`, `refunds/create`, `app/uninstalled`, plus Shopify's mandatory privacy topics (`customers/data_request`, `customers/redact`, `shop/redact`). Verify names, scopes and versions against current docs and drop any that aren't needed.
- **FR-021 (P0):** Verify HMAC against the raw body using the official framework.
- **FR-022 (P0):** Durably record a delivery envelope (shop, topic, delivery ID, event ID, API version, trigger time, receipt time, resource ID, processing state) **before** acknowledging.
- **FR-023 (P0):** Acknowledge promptly; do no business processing in the request.
- **FR-024 (P0):** Deduplicate by delivery ID; use event ID only for correlation.
- **FR-025 (P0):** The worker re-fetches the current order from the GraphQL API rather than trusting payload contents, and never overwrites newer stored state with older data.
- **FR-026 (P0):** Do not retain webhook payload bodies beyond extracting the resource ID; payloads contain customer data the app does not need.
- **FR-027 (P0):** Retry transient failures with exponential backoff and jitter; dead-letter after the configured attempts; never retry permanent failures indefinitely.
- **FR-028 (P1):** Operator-visible delivery list with status, topic, time, attempts and correlation ID; safe retry for dead-lettered deliveries.

### 7.4 Stripe connection and ingestion

- **FR-040 (P0):** The merchant connects Stripe in Settings by entering a **test-mode restricted key** with read-only permissions on the objects in FR-043. Live-mode or full secret keys are rejected in v1 with a clear message.
- **FR-041 (P0):** Validate the key by making a read call and record the Stripe account ID. Store the key encrypted; never return it to the browser after entry.
- **FR-042 (P0):** The app shows a per-connection webhook URL. The merchant creates the endpoint in Stripe and enters its signing secret, stored encrypted. (P1: create the endpoint automatically if the key has permission.) Local development uses the Stripe CLI to forward events.
- **FR-043 (P0):** Ingest and store, without card details: invoices (number, status, amount due/paid, currency, due date, metadata, description, custom fields), payments (PaymentIntent and Charge IDs, status, amount, amount captured, amount refunded, currency, created time, metadata, linked invoice or checkout session), checkout sessions from payment links (ID, status, metadata, linked PaymentIntent), and refunds (ID, payment, amount, currency, status, reason, created time).
- **FR-044 (P0):** Verify `Stripe-Signature` against the raw body with the official library and the connection's secret. Resolve the store from the endpoint's connection, never from event content.
- **FR-045 (P0):** Record each event ID uniquely before acknowledging; process asynchronously; fetch the current object from Stripe rather than relying on event order.
- **FR-046 (P0):** On connection, backfill objects created within the sync window, with pagination and checkpoints.
- **FR-047 (P0):** Every payment record carries provider, environment (`test`/`live`) and account ID; test and live data can never mix.
- **FR-048 (P0):** Convert Stripe minor units correctly per currency, including zero-decimal currencies.
- **FR-049 (P1):** Stripe connection health: last event received, last successful fetch, last error.

### 7.5 Matching payments to orders

- **FR-060 (P0):** Extract order references from Stripe objects in this order: PaymentIntent metadata, Checkout Session metadata, Invoice metadata, Invoice custom fields, then Invoice description/memo. Recognised metadata keys default to `shopify_order`, `shopify_order_name`, `shopify_order_id` and are configurable.
- **FR-061 (P0):** Resolve a reference only within the same store, by order name (e.g. `#1042`), numeric order ID or order GID.
- **FR-062 (P0): Strong evidence → automatic link.** A structured metadata reference that resolves to exactly one in-scope order creates a link with method `metadata_reference`.
- **FR-063 (P0): Medium evidence → suggestion.** An order name found in free text (description, memo, custom field) creates a suggestion, not a link.
- **FR-064 (P0): Weak evidence → suggestion.** For an unlinked payment, orders with the same currency and amount within a configurable window (default ±3 days) may be suggested, labelled "possible match". Never linked automatically.
- **FR-065 (P0):** A reference that resolves to no order or to several orders creates a *needs review* case with the raw reference shown.
- **FR-066 (P0):** A person can confirm or reject a suggestion, manually link any payment to any order in the same store, and unlink. Each action records actor, time, reason and before/after state.
- **FR-067 (P0):** Rejected suggestions are not suggested again unless the evidence changes.
- **FR-068 (P0):** One order may link to many payments (deposit and balance). One payment linking to several orders is not supported in v1; it is flagged *needs review*.
- **FR-069 (P1):** Show the merchant how to add the reference when creating invoices and payment links, so future payments match automatically.

### 7.6 Reconciliation engine and cases

- **FR-070 (P0):** Evaluate the rules in Section 8 whenever a relevant order, transaction, payment, refund, link or setting changes, and on a schedule so grace periods expire on time.
- **FR-071 (P0):** Evaluation is deterministic: the same stored evidence and settings always produce the same cases.
- **FR-072 (P0):** Each case has a stable identity (store + case type + subject), so re-evaluation updates the existing case rather than creating duplicates.
- **FR-073 (P0):** Case lifecycle: `open` → `resolved` (automatically when the condition clears, or manually) or `ignored` (manually, reason required). An ignored case reopens only if its evidence changes.
- **FR-074 (P0):** Each case stores type, severity, amount at risk and currency, the order and/or payment, a plain-language explanation, structured evidence (values compared, rule applied, data freshness), first-detected and last-evaluated times.
- **FR-075 (P0):** Reconciliation never modifies Shopify or Stripe data and never alters stored source amounts.
- **FR-076 (P0):** Every order gets a reconciliation state: `matched`, `awaiting_payment`, `exception`, `ignored` or `not_in_scope`. Every payment: `linked`, `suggested`, `unlinked`, `ignored`.
- **FR-077 (P0):** If a source's data is stale beyond a threshold (default 2 hours without successful sync or event), cases that depend on it are marked "may be out of date" rather than hidden or silently trusted.
- **FR-078 (P1):** Case history shows every state change and action.

### 7.7 Screens

Navigation: **Reconciliation** (home) · **Orders** · **Payments** · **Activity** · **Integrations** · **Settings**.

- **FR-080 (P0) Reconciliation (home):**
  - headline: count of open cases and amount at risk, per currency;
  - open cases sorted by severity, then amount, then age; filter by type, severity, status, date;
  - one-line plain explanation per case, e.g. "Order #1042 is marked paid, but no Stripe payment was found";
  - matched count and coverage for the selected period;
  - last update time for Shopify and Stripe, with a warning when stale;
  - an empty state that distinguishes "all clear" from "not connected yet" and "nothing in scope".
- **FR-081 (P0) Case detail:** side-by-side Shopify and Stripe values, evidence, rule applied, history, and actions (confirm/reject suggestion, link, unlink, ignore with reason, mark resolved, view order, view payment).
- **FR-082 (P0) Orders:** in-scope orders with name, date, recorded received, verified received, reconciliation state, financial and fulfilment status; filter by state and date. Order detail shows line items, transactions, linked payments with evidence, suggestions and related cases. Not-in-scope orders are hidden by default.
- **FR-083 (P0) Payments:** Stripe payments with amount, refunded, status, reference found, link state; filter by state and date. Payment detail shows invoice/checkout session, refunds, extracted references, link evidence and related cases.
- **FR-084 (P1) Activity:** Shopify and Stripe deliveries, sync runs and their states; retry for dead-lettered items; audit log of human actions.
- **FR-085 (P1) Integrations:** status of Shopify and Stripe — connected, degraded, disconnected, action required — with last success, last error in plain language and a next action.
- **FR-086 (P0) Settings:** Stripe connection, payment methods treated as "paid via Stripe", reference metadata keys, grace periods, suggestion window, sync window, staleness threshold.

### 7.8 Reporting

- **FR-100 (P0):** Headline figures come from one central set of definitions (Section 10).
- **FR-101 (P1):** Aging of open cases (under 1 day, 1–7 days, 8–30 days, over 30 days) by type and currency.
- **FR-102 (P1):** Period reconciliation report: in-scope orders, matched orders and amounts, open exceptions by type and amount, resolved and ignored during the period, per currency.
- **FR-103 (P1):** CSV export of cases and of the period report, tenant-scoped, with spreadsheet formula injection neutralised.
- **FR-104 (P2):** Trend of open exposure over time.

### 7.9 Integration health and troubleshooting

- **FR-110 (P0):** Record sync runs, deliveries, processing attempts, failures and last success per integration.
- **FR-111 (P0):** Correlation IDs follow work from inbound webhook through queue, worker, reconciliation and resulting database changes.
- **FR-112 (P0):** Classify errors as retryable, permanent, authentication, permission, rate-limit, validation or unknown.
- **FR-113 (P0):** Merchant UI shows safe, plain-language status and next action only; no stack traces, raw JSON or queue names.
- **FR-114 (P0):** Structured, redacted developer logs.

---

## 8. Reconciliation rules

All amounts compare in the same currency. "Recorded" and "verified" are defined in Section 5. Grace periods and thresholds are store settings. Severity: **critical** (money or goods likely lost), **high**, **medium**, **info**.

| Case type | Condition | Severity | Merchant message | Resolves automatically when |
|---|---|---|---|---|
| `PAID_WITHOUT_PAYMENT` | In-scope order with recorded received > 0, no linked payment with verified received > 0, older than the paid grace period (default 1 h) | critical if unfulfilled, else high | "Order #1042 is marked paid, but no Stripe payment was found." | A link with verified received appears, or the recorded payment is removed |
| `PAYMENT_WITHOUT_ORDER` | Succeeded payment with no link and no pending suggestion, older than the order grace period (default 24 h) | high | "₹15,000 was received in Stripe on 12 Nov but isn't linked to any order." | Payment is linked |
| `AMOUNT_MISMATCH` | Linked, same currency, recorded received ≠ verified received (beyond a 0.01 tolerance in major units) | high; shows *underpaid* or *overpaid* and the difference | "Order #1038: Shopify records 40,000 received; Stripe received 35,000 (5,000 less)." | Amounts agree |
| `CURRENCY_MISMATCH` | Linked payment currency differs from the order's recorded payment currency | high | "Order #1051 was recorded in EUR but paid in USD." | Currencies agree or link removed |
| `DUPLICATE_PAYMENT` | Two or more succeeded payments linked to one order, verified received > recorded received, and at least two of them have equal amounts | high | "Order #1060 appears to have been paid twice." | Excess refunded or amounts agree |
| `REFUND_NOT_IN_SHOPIFY` | Stripe refund on a linked payment with no matching refund recorded on the order | critical if the order is unfulfilled and not cancelled ("don't ship"), else high | "Stripe refunded 8,000 for order #1047, but Shopify still shows it as paid. Don't ship until checked." | Shopify refund recorded or order cancelled |
| `REFUND_NOT_IN_STRIPE` | Refund recorded on the order's designated method with no corresponding Stripe refund | medium | "Shopify records a refund for #1033 that wasn't made in Stripe." | Matching Stripe refund appears |
| `CANCELLED_NOT_REFUNDED` | Order cancelled, linked verified received > 0, after the paid grace period | high | "Order #1029 was cancelled but its Stripe payment hasn't been refunded." | Payment fully refunded |
| `NEEDS_REVIEW` | A reference resolves to no order or to several orders; one payment references several orders; or a link exists to an order that is no longer in scope | medium | "Payment references order '#10422', which doesn't exist in this store." | Person links, unlinks or ignores |
| `OVERDUE_INVOICE` (P1) | Stripe invoice referencing an order is past its due date and unpaid, and the order is not marked paid | info | "Invoice INV-0042 for order #1055 is overdue." | Invoice paid or voided |

**States that are not problems:**
- `matched`: linked, same currency, verified received = recorded received, no open case.
- `awaiting_payment`: order references an open invoice or has a suggestion pending, and is not marked paid. Shown, not counted as an exception.
- `not_in_scope`: paid only through Shopify checkout gateways.

A partially paid order (deposit only) is `matched` when the deposit recorded in Shopify equals the deposit received in Stripe. The outstanding balance is shown for information, not as a problem.

---

## 9. User journeys

### A — Install and connect
1. Merchant installs from the dev store; Shopify authenticates and grants scopes.
2. App creates the store record and starts the bounded order sync.
3. Home shows "Connect Stripe to start checking payments" plus how many in-scope orders were found.
4. Merchant opens Settings, enters a test-mode restricted key; app validates it and shows the webhook URL.
5. Merchant creates the endpoint in Stripe and enters the signing secret; app verifies a test event.
6. App backfills Stripe and runs reconciliation. Home shows cases or "All clear", with freshness.

Failure cases: OAuth cancelled, missing scope, live or invalid key, key missing permissions, wrong signing secret, webhook never arrives, no in-scope orders, Shopify throttling, database outage, reinstall.

### B — Morning check
1. Owner opens the app: "3 problems · ₹2,40,000 at risk".
2. Top case is critical: "Order #1042 is marked paid, but no Stripe payment was found. Not yet shipped."
3. They open it, see the Shopify side (manual payment 2,00,000) and the Stripe side (invoice INV-0042 open, unpaid), and hold the shipment.

### C — Resolve an unlinked payment
1. Case: "₹15,000 received on 12 Nov isn't linked to any order." One possible match shown: order #1050, same amount, two days earlier.
2. Operator checks and confirms. The link is recorded with their identity; the case resolves; order #1050 becomes `matched`.
3. Had no order existed, the operator would create it in Shopify; the next sync suggests or links it.

### D — Prevent shipping a refunded order
1. A Stripe refund arrives for a linked payment while the order is unfulfilled.
2. A critical `REFUND_NOT_IN_SHOPIFY` case appears: "Don't ship until checked."
3. Ops cancels or refunds the order in Shopify; the next update resolves the case automatically.

### E — Monthly report
1. Bookkeeper selects last month and opens the report.
2. Sees matched orders and amounts, open and resolved exceptions by type, per currency.
3. Exports CSV.

### F — Investigate a stale or failing integration
1. Home warns "Stripe data last updated 5 hours ago — results may be out of date".
2. Operator opens Integrations: Stripe webhook failing with "signing secret doesn't match".
3. Updates the secret; Activity shows new events processed; the warning clears.

---

## 10. Metric definitions

Implement once, centrally, and expose the definitions in code and docs. Never sum different currencies; every amount metric is per currency.

| Metric | Definition |
|---|---|
| In-scope orders | Distinct in-scope, non-test orders created in the period (store timezone) |
| Matched orders | In-scope orders in `matched` state at report time |
| Coverage | Matched ÷ in-scope orders created in the period; "not available" when zero |
| Open cases | Cases in `open` state, by type and severity |
| Amount at risk | Sum of amount at risk over open cases, per currency, counting each order or payment once |
| Unverified paid amount | Recorded received on orders with an open `PAID_WITHOUT_PAYMENT` case, per currency |
| Unclaimed received amount | Verified received on payments with an open `PAYMENT_WITHOUT_ORDER` case, per currency |
| Oldest open case | Age of the earliest first-detected open case |
| Median time to resolve | Median of (resolved − first detected) for cases resolved in the period |
| Data freshness | Time since the last successful sync or processed event, per source |

Test orders are excluded by default and shown when explicitly selected. The UI must never label these figures "revenue", "sales" or "payouts".

---

## 11. Data, privacy and financial rules

### 11.1 Multi-tenancy
- Every store-owned record has `store_id`.
- Every query and job is scoped at the service/repository layer.
- Uniqueness includes store and provider context.
- Jobs carry and revalidate store context.
- Cross-tenant tests are release blockers.

### 11.2 Privacy
- No customer names, emails, addresses or phone numbers are stored.
- Webhook payload bodies are discarded after extracting the resource ID.
- Stripe metadata is stored only for recognised reference keys; other metadata is dropped.
- Secrets (Stripe key, signing secret) are encrypted at rest and never logged or sent to the browser.
- Retention defaults: delivery envelopes 30 days; audit events 1 year; all store data deleted on Shopify's shop erasure request after uninstall.
- This PRD is not legal advice.

### 11.3 Money
- Decimal or integer minor units only; never binary floating point.
- ISO currency code stored with every amount.
- Stripe minor-unit conversion respects zero- and three-decimal currencies.
- Original source amounts are preserved; derived values never overwrite them.
- Test and live environments are strictly separate.

---

## 12. UI and UX

### 12.1 Design
Shopify Polaris and App Bridge, following the current template.

### 12.2 Every view supports
Loading, empty, stale, partial failure, permission error, network error, loaded, and a next action where relevant.

### 12.3 Language
- Plain sentences that name the order, the amount and the action: "Order #1042 is marked paid, but no Stripe payment was found."
- Say what to do: "Check the invoice in Stripe before shipping."
- Show uncertainty: "Possible match — please confirm."
- Never show stack traces, raw JSON or internal names.

### 12.4 Accessibility
Keyboard navigation, labelled controls, severity shown by text and icon as well as colour, responsive layout, store-timezone dates (with the timezone shown), amounts with currency codes, confirmation for unlink and ignore.

---

## 13. Security requirements

- **SEC-001:** No secrets in source control or frontend bundles.
- **SEC-002:** Validate Shopify session context on every protected request.
- **SEC-003:** Verify Shopify and Stripe webhook signatures against raw bodies.
- **SEC-004:** Constant-time comparison wherever verification is manual.
- **SEC-005:** CSRF protection per the Shopify framework.
- **SEC-006:** Tenant scoping in services and repositories, not only the UI.
- **SEC-007:** Validate and bound all external input, including reference strings from Stripe.
- **SEC-008:** Stripe keys restricted, read-only and test-mode only in v1.
- **SEC-009:** Least-privilege Shopify scopes.
- **SEC-010:** Encrypt stored Stripe credentials; support key rotation.
- **SEC-011:** Redact secrets and personal data from logs.
- **SEC-012:** TLS in deployed environments.
- **SEC-013:** Never store card data.
- **SEC-014:** Audit every human link, unlink, confirm, reject, ignore, resolve and retry.
- **SEC-015:** Neutralise formula injection in CSV exports.
- **SEC-016:** Treat all text from Stripe and Shopify (descriptions, memos, metadata) as untrusted data when rendering.

---

## 14. Reliability and performance

- Webhook handlers verify and durably record quickly (target p95 under 1 s locally).
- External calls have timeouts.
- Retries use backoff with jitter and distinguish transient from permanent errors.
- Jobs and reconciliation are idempotent.
- Multi-row state changes run in transactions.
- Provider reads are paginated and throttle-aware.
- Dashboard queries are tenant-scoped and indexed.
- If Stripe is disconnected, Shopify data and existing cases remain viewable and marked stale.
- If the Python service is down, the case list and detail screens still work; only summary and report figures show "temporarily unavailable".

---

## 15. Testing requirements

### Unit
- Every Section 8 rule, including boundaries and tolerances.
- Reference extraction and resolution.
- Evidence levels and suggestion logic.
- Case lifecycle, including ignore → evidence change → reopen.
- In-scope classification.
- Recorded and verified amount calculation.
- Minor-unit conversion for 0-, 2- and 3-decimal currencies.
- Grace-period timing.
- Retry classification.
- Redaction.
- CSV escaping.

### Integration
- Migrations and repositories on real PostgreSQL.
- Shopify GraphQL client with recorded fixtures.
- Shopify webhook verification and processing.
- Stripe signature verification and event processing.
- Stripe backfill pagination.
- Queue retry and dead-letter.
- The reconciliation engine over database state.
- Python service contracts.

### End-to-end
- Seeded store: home screen shows exactly the expected cases.
- Confirm a suggestion.
- Manual link and unlink.
- Ignore and reopen.
- Stale-data warning.
- Integration error and retry.
- Tenant isolation.
- CSV export.

### Mandatory edge cases
- Duplicate Shopify delivery, and two deliveries for one event.
- Duplicate Stripe event.
- Out-of-order webhooks: an old update arriving after a new one.
- Invalid HMAC or signature.
- Missing event ID.
- Wrong signing secret.
- Live key entered.
- Key lacking permissions.
- Revoked key.
- API timeout and throttling.
- Partial backfill or sync, then resume.
- Uninstall and reinstall.
- Order name matches two orders.
- Reference to a non-existent order.
- Deposit plus balance on one order.
- One payment referencing two orders.
- Partial refund and multiple refunds.
- Refund after fulfilment versus before.
- Cancelled order with a payment kept.
- Zero-decimal currency.
- Mixed currencies in one period.
- Two orders with the same amount on the same day (must not auto-link).
- Payment arrives within the grace period (no case) and after it (case).
- Stale source.
- Queue worker unavailable, database unavailable, Redis unavailable between commit and enqueue.
- Empty store; store with no in-scope orders; large paginated store.
- Cross-tenant read, action and job.

---

## 16. Demo data and scenarios

Demo data is created **in real test systems** where possible: real orders in the Shopify development store (created by a separate seeding script with its own credentials; the product app stays read-only) and real Stripe test-mode invoices, payment links and payments. Anything that cannot be created that way is labelled "Demo". A reset script may only touch the dev store and Stripe test mode, and refuses to run against live keys or production.

Deterministic scenarios and expected results:

| # | Scenario | Expected |
|---|---|---|
| 1 | Invoice with `shopify_order` metadata, paid in full; order marked paid same amount | `matched` (auto-link) |
| 2 | Order marked paid; referenced invoice unpaid | `PAID_WITHOUT_PAYMENT`, critical |
| 3 | Payment link paid; no order references it; one same-amount order 2 days earlier | `PAYMENT_WITHOUT_ORDER` with one "possible match" |
| 4 | Linked; Shopify records 40,000, Stripe received 35,000 | `AMOUNT_MISMATCH`, underpaid 5,000 |
| 5 | Deposit 50% recorded and paid | `matched`, balance outstanding shown |
| 6 | Linked payment fully refunded in Stripe; order unfulfilled | `REFUND_NOT_IN_SHOPIFY`, critical "don't ship" |
| 7 | Order cancelled; linked payment not refunded | `CANCELLED_NOT_REFUNDED` |
| 8 | Same invoice paid twice | `DUPLICATE_PAYMENT` |
| 9 | Invoice memo mentions "#1061" (no metadata) | Suggestion only; no case until grace period passes |
| 10 | Metadata references "#9999" (no such order) | `NEEDS_REVIEW` |
| 11 | Order paid via Shopify checkout | `not_in_scope`, not shown by default |
| 12 | Same Shopify webhook delivered twice | One processing effect |
| 13 | Webhook processing fails permanently | Dead-lettered; visible in Activity; retryable |
| 14 | Order paid in EUR, payment in USD | `CURRENCY_MISMATCH` |

---

## 17. Release acceptance checklist

### Platform
- [ ] Clean setup works from docs.
- [ ] Migrations run on an empty database.
- [ ] Health and readiness checks work.
- [ ] CI lint, types and tests pass.
- [ ] No secrets in git or frontend bundles.

### Shopify
- [ ] Dev store install succeeds; session persisted.
- [ ] Only documented scopes requested.
- [ ] Sync is paginated, bounded and restartable.
- [ ] Webhooks registered and HMAC-verified.
- [ ] Duplicate and out-of-order deliveries are safe.
- [ ] Payload bodies not retained.
- [ ] Uninstall and erasure handled.

### Stripe
- [ ] Only test-mode restricted keys accepted.
- [ ] Credentials encrypted.
- [ ] Signature verification works per connection.
- [ ] Backfill and events ingest invoices, payments, checkout sessions and refunds.
- [ ] Refunds are separate records.
- [ ] No card data stored.

### Reconciliation
- [ ] All Section 16 scenarios produce exactly their expected results.
- [ ] No automatic link from amount, email or time.
- [ ] Suggestions require confirmation.
- [ ] Every case shows evidence and freshness.
- [ ] Every human action is audited.
- [ ] Re-evaluation never duplicates cases.
- [ ] Ignored cases reopen on evidence change.

### Product
- [ ] Metrics have central definitions.
- [ ] Currencies never summed together.
- [ ] Freshness visible on every screen.
- [ ] Empty, stale and error states exist.
- [ ] CSV export tenant-scoped and safe.
- [ ] Merchant guidance on adding order references exists.

### Engineering
- [ ] Tenant isolation tests pass.
- [ ] Retry and dead-letter tests pass.
- [ ] Logs carry correlation IDs and no secrets.
- [ ] Known limitations documented.
- [ ] Demo script and diagrams current.

---

## 18. Risks and mitigations

| Risk | Why it matters | Mitigation |
|---|---|---|
| Merchants don't add order references in Stripe | Few automatic links; many suggestions | Clear in-app guidance (FR-069); weak-evidence suggestions make manual linking fast; P2 helper to generate a reference string |
| False matches | Destroys trust; could hide a real loss | Strict evidence levels; no auto-link on weak evidence; tests assert zero false links |
| Timing false alarms | Order and payment arrive minutes apart | Grace periods; staleness markers |
| Shopify transaction semantics differ from assumptions | Recorded-received calculation wrong | Verify against current GraphQL schema and real dev-store orders; contract tests on recorded fixtures |
| Protected customer data requirements for order access | Could block order reads or webhooks | Store no customer data; verify requirements early; document the dev-store configuration |
| Stripe metadata conventions vary by object | References missed | Read references from PaymentIntent, Checkout Session and Invoice; document precedence |
| Mixed currencies | Misleading totals | Per-currency everywhere; currency-mismatch case |
| Too much infrastructure | Slows delivery | Modular monolith, one queue, one database, small Python service |
| Demo data mistaken for live | Misleading | Real test systems; "Demo" labels where synthetic; live keys rejected |

---

## 19. Open decisions and assumptions

Record each in `docs/DECISIONS.md`.

1. **Distribution:** development / custom app on a controlled dev store; no App Store listing.
2. **Shopify API version:** choose a currently supported stable version at scaffold time; pin it once.
3. **Stripe auth:** merchant-supplied restricted key in v1; Stripe Connect OAuth later.
4. **Default "paid via Stripe" methods:** Shopify's manual payment method, plus any custom manual methods the merchant selects. Verify how these appear in the GraphQL API.
5. **Default grace periods:** 1 h for paid-without-payment, 24 h for payment-without-order. Revisit with real usage.
6. **Many-orders-per-payment:** unsupported in v1; flagged for review.
7. **Marketing:** deferred (Appendix B). Revisit only if the target role emphasises marketing analytics.
8. **Hosting:** local Docker Compose first; choose hosting after the app is stable.
9. **Retention:** defaults in Section 11.2; production policy before any real launch.

---

## 20. Documentation deliverables

- `README.md`: overview and quick start.
- `docs/PRD.md`, `docs/ARCHITECTURE.md`, `docs/DECISIONS.md`, `docs/IMPLEMENTATION_STATUS.md`.
- `docs/SHOPIFY_SETUP.md`: Partner app, dev store, scopes, protected data configuration.
- `docs/STRIPE_SETUP.md`: test account, restricted key permissions, webhook endpoint, Stripe CLI forwarding.
- `docs/MERCHANT_GUIDE.md`: how to add order references to invoices and payment links; what each case means and what to do.
- `docs/OPERATIONS_RUNBOOK.md`: sync, webhook, queue and reconciliation troubleshooting.
- `docs/DEMO_SCRIPT.md`: reproducible demo using the Section 16 scenarios.

---

## 21. Definition of done

MERCHANTPULSE v1 is done when:

1. A developer can run it from a clean checkout using documented instructions.
2. A Shopify development store can install it.
3. In-scope orders and transactions sync through GraphQL with pagination and checkpoints.
4. Shopify webhooks are verified, durably recorded, deduplicated, processed asynchronously and safely retried.
5. A Stripe test account can be connected; invoices, payments and refunds are ingested through signed webhooks and backfill.
6. Payments link to orders only with explicit evidence or human confirmation.
7. Every Section 8 rule is implemented and every Section 16 scenario yields its expected result.
8. The merchant can work through the exceptions queue with evidence, actions and an audit trail.
9. Freshness and integration health are visible and accurate.
10. Automated tests cover the major success and failure paths.
11. Security, tenant-isolation and secret-handling checks pass.
12. The documentation accurately describes what is real, simulated, incomplete and externally blocked.

---

## Appendix A — FDE interview demonstration checklist

The candidate should be able to demonstrate and explain:

1. How a merchant pain (manual Stripe-vs-Shopify matching) was found and turned into a scoped product, and why general dashboards were cut.
2. Installing a Shopify app; OAuth, sessions and least-privilege scopes.
3. Querying Shopify GraphQL with pagination and throttling.
4. Receiving, verifying and deduplicating Shopify and Stripe webhooks; why processing is asynchronous and idempotent; why the worker re-fetches canonical state.
5. Why the app never auto-matches on amount, and how evidence levels work.
6. Walking through each reconciliation rule with a live example.
7. Diagnosing a failed integration using correlation IDs, Activity and logs.
8. SQL for exposure, aging and coverage.
9. Currency and minor-unit pitfalls.
10. Tenant isolation, secret encryption and data minimisation (no customer data stored).
11. How a merchant is onboarded and how a production incident would be handled.

## Appendix B — Deferred: marketing and attribution

UTM capture, first-party tracking, attribution models, GA4 Measurement Protocol and Meta Ads reporting are **out of v1**. Shopify Analytics already offers marketing attribution, and building it here adds external setup without strengthening the core reconciliation story.

If revisited, the preferred approach is a Shopify Web Pixel extension (order-linked `checkout_completed` events with Shopify's consent handling) rather than a separate demo storefront. The v1.0 requirements (FR-070 to FR-078) remain the reference for that work.
