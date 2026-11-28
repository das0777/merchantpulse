# MERCHANTPULSE — Technical Architecture

**Document status:** Implementation baseline
**Version:** 2.0
**Prepared:** 27 November 2026
**Companion document:** `PRD.md`

---

## Changes from v1.0

- The product is now Shopify ↔ Stripe payment reconciliation. The **reconciliation engine** is the central domain module.
- Removed: marketing events, attribution tables and queues, GA4, the products table, the customer table, the general KPI service.
- Added: Shopify order transactions, Stripe invoices and checkout sessions, payment references, order–payment links with evidence levels, reconciliation cases and case history, per-store settings, encrypted credential storage.
- Webhook handling changed to **notify-then-fetch**: payload bodies are discarded; the worker fetches current state from the provider.
- Durable delivery: the inbox row is committed first, then a sweeper re-queues anything not yet queued, replacing the "return failure if Redis is down" option.
- The Stripe webhook endpoint is per connection, so the store is identified by which secret verified the signature.
- The Python service is now a read-only **reconciliation reporting** service (exposure, aging, period report, CSV). It does not decide matches or cases.
- Prisma is the single migration owner; Python reads through a read-only database role.

---

## 0. Architecture summary

### 0.1 Baseline

| Concern | Choice |
|---|---|
| Shopify app and UI | Shopify-maintained React Router app template, TypeScript, React, Polaris, App Bridge |
| Application runtime | Node.js LTS app server: Shopify auth, embedded routes, GraphQL calls, Shopify and Stripe webhook ingress |
| Background work | Separate Node worker process sharing the same codebase |
| Database | PostgreSQL, the only system of record |
| ORM and migrations | Prisma (template default), switched from SQLite to PostgreSQL; sole migration owner |
| Queue | Redis + BullMQ, the only job system |
| Reporting | Python FastAPI service, read-only database role, internal only |
| Payment provider | Stripe test mode, restricted read-only key per store |
| Local development | Docker Compose (PostgreSQL, Redis, Python service); Shopify CLI for the dev tunnel; Stripe CLI for webhook forwarding |
| Deployment | Container-compatible; provider chosen later |

### 0.2 Stance

**A modular monolith plus one bounded Python reporting service.**

The Node application owns everything transactional:
- ingestion;
- matching;
- the reconciliation engine;
- cases;
- human actions;
- audit.

Python only reads, to produce aggregate figures and reports. If Python is unavailable, the merchant can still see and work every case.

### 0.3 Traps this design avoids

1. A Shopify "paid" status is a claim, not proof of payment.
2. A Shopify order and a Stripe payment are different objects with no shared key. They are linked only through explicit evidence.
3. Same amount and date is not evidence of a match.
4. Webhooks are notifications: duplicated, delayed, reordered. Fetch current state; never trust arrival order.
5. Delivery ID deduplicates deliveries; event ID correlates them.
6. A queue is at-least-once. All effects must be idempotent.
7. A database commit and a Redis enqueue are not atomic.
8. Stripe amounts are in minor units, and not every currency has two decimals.
9. Metadata set on a Stripe Invoice or Payment Link does not automatically appear on the PaymentIntent. Read references from every relevant object.
10. Never sum amounts in different currencies.

---

## 1. System context

```mermaid
flowchart LR
    Merchant[Merchant / Operator]
    Admin[Shopify Admin]
    Shopify[Shopify Platform]
    Stripe[Stripe - test mode]
    App[MERCHANTPULSE<br/>Node + React Router]
    Worker[Node Worker]
    DB[(PostgreSQL)]
    Redis[(Redis)]
    Py[Python Reporting]
    Merchant --> Admin --> App
    Shopify -- webhooks --> App
    Stripe -- signed webhooks --> App
    App --> DB
    App --> Redis
    Redis --> Worker
    Worker --> DB
    Worker -- GraphQL reads --> Shopify
    Worker -- API reads --> Stripe
    App -- internal HTTP --> Py
    Py -- read-only --> DB
```

| System | Direction | Purpose | Trust boundary |
|---|---|---|---|
| Shopify Admin GraphQL API | App → Shopify | Orders, transactions, refunds, shop settings | OAuth session; approved scopes |
| Shopify webhooks | Shopify → App | Change notifications | HMAC on raw body |
| Stripe API | App → Stripe | Invoices, PaymentIntents, Charges, Checkout Sessions, Refunds | Restricted, read-only, test-mode key per store |
| Stripe webhooks | Stripe → App | Change notifications | Per-connection signing secret |
| Merchant browser | Both ways | Embedded UI | Shopify session token |
| Python reporting | App → Python | Aggregates and reports | Internal network + service token |

Both external providers are **read-only** in v1. The app never writes to Shopify or Stripe.

---

## 2. Modules

```mermaid
flowchart TB
    subgraph Node["Node application (web + worker)"]
      UI[Embedded UI routes]
      WH[Webhook ingress]
      Store[StoreManagement]
      SI[ShopifyIngestion]
      PI[StripeIngestion]
      Match[Matching]
      Recon[ReconciliationEngine]
      Cases[CaseManagement]
      Health[IntegrationHealth]
      Audit[Audit]
      Sec[Secrets]
      Repo[Repositories]
      Jobs[Queue producers / processors]
    end
    UI --> Cases
    UI --> Match
    UI --> Store
    UI --> Health
    WH --> Jobs
    Jobs --> SI
    Jobs --> PI
    SI --> Recon
    PI --> Match
    Match --> Recon
    Recon --> Cases
    Cases --> Audit
    Match --> Audit
    PI --> Sec
    Repo --> DB[(PostgreSQL)]
    Jobs --> R[(Redis)]
    UI -.reports.-> Py[Python Reporting]
```

| Module | Owns |
|---|---|
| `StoreManagement` | Store lifecycle (install, uninstall, erasure), store settings |
| `ShopifyIngestion` | Bulk/incremental order sync, webhook processing, canonical order fetch, in-scope classification, recorded-received calculation |
| `StripeIngestion` | Connection validation, backfill, event processing, canonical object fetch, minor-unit conversion |
| `Matching` | Reference extraction, reference resolution, evidence levels, links, suggestions, manual link/unlink |
| `ReconciliationEngine` | Pure rule evaluation: evidence in, findings out (Section 7) |
| `CaseManagement` | Applying findings to cases, lifecycle, human actions, case history |
| `IntegrationHealth` | Connection state, freshness, sync runs, deliveries, error classification |
| `Audit` | Append-only record of human and system actions |
| `Secrets` | Encryption and decryption of stored provider credentials |

Modules share one database but call each other through service interfaces, never through each other's tables or internals.

---

## 3. Technology choices

| Concern | Selection | Notes |
|---|---|---|
| Runtime | Node.js LTS supported by the template | Pin major version in `.nvmrc` / `engines` |
| Language | TypeScript (strict); Python 3.12+ | No `any` in domain contracts |
| UI | React + Polaris + App Bridge | As the template provides |
| Shopify API | GraphQL Admin API | Version pinned in one constant |
| Stripe API | Official `stripe` Node SDK | API version pinned in one constant |
| ORM | Prisma on PostgreSQL | Shopify Prisma session storage adapter |
| Queue | BullMQ on Redis | One queue system |
| Validation | Zod (Node), Pydantic (Python) | At every external boundary |
| Money | Decimal library (e.g. decimal.js) in Node; `Decimal` in Python; `NUMERIC(20,6)` in SQL | Never `number` arithmetic for money |
| Reporting | FastAPI + SQLAlchemy Core (read-only queries, no ORM models, no migrations) | |
| Tests | Vitest (Node), pytest (Python), Playwright (E2E) | No duplicate runners |
| Logging | pino (Node), structlog (Python) | JSON, correlation IDs, redaction |
| CI | GitHub Actions | Lint, typecheck, unit, integration (service containers), build |

### 3.1 API version policy

At bootstrap:
1. Check Shopify's currently supported stable Admin GraphQL versions and Stripe's current API version.
2. Select and pin each in a single config constant (`app/config/versions.ts`).
3. Record the versions and the review date in `docs/DECISIONS.md`.
4. Never copy a version from an old example.
5. Add an upgrade checklist and contract tests against recorded fixtures.

---

## 4. Repository layout

Adapt the generated template; do not restructure it blindly.

```text
merchantpulse/
├── app/
│   ├── routes/                       # template routes (embedded pages, webhooks, health)
│   ├── components/
│   ├── config/                       # env parsing, pinned API versions
│   ├── modules/
│   │   ├── store/
│   │   ├── shopify-ingestion/
│   │   ├── stripe-ingestion/
│   │   ├── matching/
│   │   ├── reconciliation/           # pure rule engine + types
│   │   ├── cases/
│   │   ├── integration-health/
│   │   ├── audit/
│   │   └── secrets/
│   ├── jobs/                         # queue definitions, processors, sweeper, scheduler
│   ├── lib/                          # money, logging, errors, correlation, tenancy guard
│   ├── worker.ts                     # worker entry point
│   └── shopify.server.ts             # template auth config
├── prisma/
│   ├── schema.prisma
│   └── migrations/
├── python-reporting/
│   ├── merchantpulse_reporting/
│   │   ├── api/
│   │   ├── definitions/              # metric definitions (single source)
│   │   ├── queries/
│   │   └── schemas/
│   ├── tests/
│   └── pyproject.toml
├── scripts/
│   ├── seed-shopify/                 # separate credentials; creates dev-store orders
│   ├── seed-stripe/                  # creates test-mode invoices, links, payments
│   ├── reset-demo/                   # refuses live keys / production
│   └── verify-env/
├── tests/
│   ├── fixtures/                     # recorded Shopify GraphQL + Stripe objects/events
│   ├── integration/
│   └── e2e/
├── docs/
├── docker-compose.yml
├── .env.example
└── package.json
```

---

## 5. Request and data flows

### 5.1 Embedded page request

1. Merchant opens the app in Shopify Admin.
2. The route loader or action calls `authenticate.admin(request)`.
3. The server resolves the shop to a `store_id` from the verified session.
4. Services receive a `TenantContext { storeId }`; repositories require it.
5. The response contains only that store's data.

Never accept a store identifier from the browser as authority. If one is supplied, compare it with the session and reject a mismatch.

### 5.2 Initial Shopify sync

```mermaid
sequenceDiagram
    participant A as App
    participant Q as BullMQ
    participant W as Worker
    participant S as Shopify GraphQL
    participant D as PostgreSQL
    A->>D: Create sync_run (pending)
    A->>Q: Enqueue shopify-sync {storeId, syncRunId}
    Q->>W: Run
    loop each page
      W->>S: orders(query: updated_at window, after: cursor)
      S-->>W: page + pageInfo + cost
      W->>D: TX: upsert orders, line items, transactions; save cursor
      W->>W: wait if throttle budget low
    end
    W->>D: Mark sync_run complete
    W->>Q: Enqueue reconcile {storeId, scope: store}
```

Requirements:
- Bounded window (default 60 days).
- Cursor checkpoint committed with each page.
- Upserts keyed by `(store_id, shopify_order_gid)`.
- Throttle-aware pacing.
- Retry only transient errors.
- Partial progress visible.
- No unbounded in-memory result sets.
- Resumable from the checkpoint.

The same job, with `updated_at >= last_successful_sync - overlap`, is the periodic **catch-up sync** (default every 30 minutes) that recovers missed webhooks.

For very large stores, Shopify bulk operations are a later optimisation; cursor pagination is sufficient for v1.

### 5.3 Webhook ingestion (both providers): notify-then-fetch

```mermaid
sequenceDiagram
    participant P as Shopify / Stripe
    participant H as Webhook route
    participant D as PostgreSQL
    participant Q as BullMQ
    participant W as Worker
    participant API as Provider API
    P->>H: POST + headers + raw body
    H->>H: Verify signature (raw body)
    H->>H: Extract IDs (delivery/event, topic, resource ID)
    H->>D: INSERT webhook_deliveries ON CONFLICT DO NOTHING
    H->>Q: Try enqueue (jobId = delivery row id)
    H-->>P: 200
    Q->>W: Process
    W->>D: Load delivery; check store active
    W->>API: Fetch current resource
    W->>D: TX: guarded upsert; mark processed
    W->>Q: Enqueue reconcile (scope: affected order/payment)
```

Rules:
1. **Verify first.** Shopify: `authenticate.webhook(request)` from the template. Stripe: `stripe.webhooks.constructEvent(rawBody, header, connectionSecret)`.
2. **Record before acknowledging.** If the insert fails (database down), return 5xx so the provider retries.
3. **Duplicates.** If the unique insert hits an existing row, return 200 and do nothing more.
4. **Enqueue failure is not fatal.** If Redis is unavailable after the row commits, still return 200. The row is `received` and not yet `queued`; the **sweeper** (every minute) enqueues rows in `received` older than 30 seconds. BullMQ `jobId` equals the delivery row ID, so double-enqueueing is harmless.
5. **Discard payload.** Store only extracted identifiers (resource ID and its `updated_at` for Shopify; object ID and type for Stripe). The body is not persisted.
6. **Fetch canonical state.** The worker fetches the current order or Stripe object. This removes dependence on payload content and delivery order.
7. **Guarded upsert.** Write only if the fetched `updatedAt` (Shopify) is newer than or equal to the stored value. Stripe objects are fetched fresh, so the latest fetch wins.
8. **Mark processed** in the same transaction as the domain write.
9. On transient failure, retry with backoff and jitter (default 8 attempts). On permanent failure or exhaustion, set `dead_lettered` with a safe error code.

### 5.4 Stripe connection and backfill

1. The merchant submits a restricted key in Settings (server action).
2. Validate the format: accept `rk_test_` only; reject `sk_` and any `_live_` key with a specific message.
3. Call Stripe (e.g. retrieve the account and list one invoice) to confirm the key works and has the needed read permissions. Record the account ID.
4. Encrypt and store the key. Create the `integration_connections` row (`pending_webhook`).
5. Show the endpoint URL `/webhooks/stripe/{connectionId}` and the list of event types to enable.
6. The merchant enters the signing secret (`whsec_`); encrypt and store it.
7. The connection becomes `active` on the first verified event, or when the merchant clicks "Send test" and the event arrives.
8. Enqueue `stripe-backfill`, which lists invoices, PaymentIntents, Checkout Sessions and refunds created within the window, with pagination, checkpoints and upserts.

Event types to enable (verify against current Stripe docs):
- `invoice.finalized`, `invoice.paid`, `invoice.payment_failed`, `invoice.voided`, `invoice.marked_uncollectible`, `invoice.updated`;
- `payment_intent.succeeded`, `payment_intent.payment_failed`, `payment_intent.canceled`;
- `checkout.session.completed`;
- `charge.refunded`, `refund.created`, `refund.updated`.

### 5.5 Reconciliation flow

```mermaid
sequenceDiagram
    participant T as Trigger (ingest / link / settings / timer)
    participant Q as BullMQ
    participant W as Worker
    participant D as PostgreSQL
    T->>Q: reconcile {storeId, scope}
    Q->>W: Run
    W->>D: BEGIN; advisory lock (store, order-group)
    W->>D: Load evidence bundle
    W->>W: Matching: refresh auto-links / suggestions
    W->>W: Engine: evaluate(bundle, settings, now) -> findings
    W->>D: Apply findings to cases (upsert / auto-resolve / reopen)
    W->>D: Update order & payment reconciliation state
    W->>D: COMMIT
```

- **Scope:** one order (plus its linked payments), one payment (plus its linked or referenced orders), or the whole store (after sync, backfill or a settings change).
- **Grace timers:** when a finding is suppressed only by a grace period, the job schedules a delayed `reconcile` for the moment it expires. A scheduled store-wide sweep every 15 minutes is the safety net.
- **Locking:** a transaction-scoped Postgres advisory lock on `(store_id, group key)` prevents two workers evaluating the same order group concurrently.
- **Idempotency:** cases are keyed by `(store_id, case_type, subject_key)`. Repeating evaluation over unchanged evidence produces no writes beyond `last_evaluated_at`.

### 5.6 Reporting call

1. The home loader asks `ReportingClient.summary(storeId, from, to)` with a 2-second timeout.
2. The Node app sends the internal service token. Python validates the store ID and date range and queries using the read-only role.
3. On timeout or error, the loader renders the case list normally and shows "Summary temporarily unavailable" for the headline figures.

---

## 6. Data model

UUID primary keys internally; external IDs stored as strings; money as `NUMERIC(20,6)` with a `CHAR(3)` currency; timestamps `TIMESTAMPTZ` in UTC. Every store-owned table has `store_id`.

### 6.1 Entity overview

```mermaid
erDiagram
    STORE ||--|| STORE_SETTINGS : has
    STORE ||--o{ ORDER : contains
    ORDER ||--o{ ORDER_LINE_ITEM : has
    ORDER ||--o{ ORDER_TRANSACTION : has
    STORE ||--o{ INTEGRATION_CONNECTION : configures
    INTEGRATION_CONNECTION ||--o{ ENCRYPTED_SECRET : holds
    STORE ||--o{ PROVIDER_INVOICE : records
    STORE ||--o{ PAYMENT : records
    PAYMENT ||--o{ REFUND : has
    PAYMENT ||--o{ PAYMENT_REFERENCE : carries
    PROVIDER_INVOICE ||--o{ PAYMENT_REFERENCE : carries
    ORDER ||--o{ ORDER_PAYMENT_LINK : linked
    PAYMENT ||--o{ ORDER_PAYMENT_LINK : linked
    STORE ||--o{ RECONCILIATION_CASE : has
    RECONCILIATION_CASE ||--o{ CASE_EVENT : history
    STORE ||--o{ WEBHOOK_DELIVERY : receives
    STORE ||--o{ SYNC_RUN : runs
    STORE ||--o{ AUDIT_EVENT : records
```

### 6.2 Tables

**`Session`** — the Shopify Prisma session adapter's own model. Do not duplicate it.

**`stores`**
- `id`
- `shop_domain` (unique)
- `shopify_shop_gid`
- `timezone`
- `currency`
- `status` (`installed` | `uninstalled` | `erased`)
- `installed_at`, `uninstalled_at`, `created_at`, `updated_at`

There is no `merchants` table in v1: Shopify identifies stores, not owners. Add one later if multi-store agencies need it.

**`store_settings`** (1:1 with store)
- `paid_via_stripe_methods TEXT[]` (default `['manual']`; verify the exact gateway value)
- `reference_metadata_keys TEXT[]` (default `['shopify_order','shopify_order_name','shopify_order_id']`)
- `paid_grace_minutes INT` (default 60)
- `order_grace_minutes INT` (default 1440)
- `suggestion_window_days INT` (default 3)
- `amount_tolerance NUMERIC` (default 0.01)
- `sync_window_days INT` (default 60)
- `stale_after_minutes INT` (default 120)
- `updated_at`, `updated_by`

**`orders`**
- `id`, `store_id`
- `shopify_order_gid`, `order_name`, `order_number`
- `created_at_source`, `updated_at_source`, `cancelled_at_source`, `closed_at_source`
- `financial_status`, `fulfillment_status`
- `currency`, `presentment_currency`, `total_amount`
- `payment_method_names TEXT[]`
- `test_order`
- `in_scope BOOLEAN`
- `recorded_received NUMERIC`, `recorded_currency CHAR(3)` — derived, recomputed on ingest
- `recon_state` (`matched` | `awaiting_payment` | `exception` | `ignored` | `not_in_scope`)
- `synced_at`
- Unique `(store_id, shopify_order_gid)`
- Index `(store_id, order_name)`, `(store_id, in_scope, created_at_source)`, `(store_id, recon_state)`

**`order_line_items`**
- `id`, `store_id`, `order_id`
- `shopify_line_item_gid`, `title`, `sku`, `quantity`, `unit_price`, `currency`
- Unique `(store_id, shopify_line_item_gid)`

**`order_transactions`**
- `id`, `store_id`, `order_id`
- `shopify_transaction_gid`
- `kind` (`sale` | `capture` | `authorization` | `refund` | `void` …)
- `status`, `gateway`, `is_manual_method BOOLEAN`
- `amount`, `currency`
- `parent_transaction_gid`
- `processed_at_source`
- Unique `(store_id, shopify_transaction_gid)`

**`integration_connections`**
- `id`, `store_id`
- `provider` (`stripe`), `environment` (`test` | `live`)
- `external_account_id`
- `status` (`pending_webhook` | `active` | `degraded` | `action_required` | `disconnected`)
- `last_event_at`, `last_success_at`, `last_error_at`, `safe_error_code`
- `backfill_checkpoint JSONB`
- `created_at`, `updated_at`
- Unique `(store_id, provider, environment)` for v1

**`encrypted_secrets`**
- `id`, `store_id`, `connection_id`
- `kind` (`stripe_api_key` | `stripe_webhook_secret`)
- `ciphertext BYTEA`, `iv BYTEA`, `auth_tag BYTEA`, `key_version INT`
- `last4`
- `created_at`, `rotated_at`
- Unique `(connection_id, kind)`

**`provider_invoices`**
- `id`, `store_id`, `connection_id`
- `provider_invoice_id`, `number`
- `status` (`draft` | `open` | `paid` | `void` | `uncollectible`)
- `amount_due`, `amount_paid`, `currency`
- `due_at`, `created_at_provider`, `updated_seen_at`
- `description_excerpt` — length-bounded, for reference extraction only
- Unique `(store_id, connection_id, provider_invoice_id)`

**`payments`**
- `id`, `store_id`, `connection_id`
- `provider`, `environment`, `provider_account_id`
- `provider_payment_intent_id`, `provider_charge_id`
- `provider_invoice_id` NULL, `provider_checkout_session_id` NULL
- `status`
- `amount`, `amount_captured`, `amount_refunded`, `currency`
- `created_at_provider`
- `link_state` (`linked` | `suggested` | `unlinked` | `ignored`)
- `last_event_id`, `fetched_at`
- Unique `(store_id, provider, environment, provider_payment_intent_id)`
- Index `(store_id, link_state, created_at_provider)`, `(store_id, currency, amount)`

**`refunds`**
- `id`, `store_id`, `payment_id`
- `provider_refund_id`, `amount`, `currency`, `status`, `reason`
- `created_at_provider`
- Unique `(store_id, provider_refund_id)`

**`payment_references`** — references extracted from Stripe objects
- `id`, `store_id`, `payment_id` NULL, `invoice_id` NULL
- `source_object` (`payment_intent` | `checkout_session` | `invoice_metadata` | `invoice_custom_field` | `invoice_text`)
- `source_key`, `raw_value` (bounded length)
- `normalised_value`
- `strength` (`strong` | `medium`)
- `resolved_order_id` NULL
- `resolution` (`resolved` | `not_found` | `multiple`)
- Unique `(store_id, coalesce(payment_id, invoice_id), source_object, source_key, normalised_value)`

**`order_payment_links`**
- `id`, `store_id`, `order_id`, `payment_id`
- `status` (`active` | `suggested` | `rejected` | `removed`)
- `method` (`metadata_reference` | `text_reference` | `amount_window` | `manual`)
- `evidence JSONB` — the reference ID and value, or the compared amount, currency and dates
- `evidence_fingerprint`
- `created_by_type` (`system` | `user`), `created_by_ref`
- `decided_by_ref`, `decided_at`, `created_at`, `updated_at`
- Partial unique index `(store_id, order_id, payment_id) WHERE status IN ('active','suggested')`
- Partial unique index `(store_id, payment_id) WHERE status = 'active'` — one order per payment in v1

**`reconciliation_cases`**
- `id`, `store_id`
- `case_type`, `subject_key` (e.g. `order:<id>`, `payment:<id>`, `order:<id>|payment:<id>`)
- `order_id` NULL, `payment_id` NULL
- `status` (`open` | `resolved` | `ignored`)
- `severity`
- `amount_at_risk`, `currency`
- `message_params JSONB` — used to render the plain-language message
- `evidence JSONB`, `evidence_fingerprint`
- `stale_sources TEXT[]`
- `first_detected_at`, `last_evaluated_at`, `resolved_at`
- `resolution` (`auto` | `manual`), `ignored_reason`
- `rule_version`
- Unique `(store_id, case_type, subject_key)`
- Index `(store_id, status, severity, first_detected_at)`

**`case_events`** — append-only case history
- `id`, `store_id`, `case_id`
- `event` (`opened` | `updated` | `auto_resolved` | `resolved` | `ignored` | `reopened`)
- `actor_type`, `actor_ref`
- `from_status`, `to_status`
- `details JSONB`
- `correlation_id`, `created_at`

**`webhook_deliveries`**
- `id`, `store_id`, `provider`, `connection_id` NULL
- `provider_delivery_id` — Shopify delivery ID, or Stripe event ID
- `provider_event_id` NULL
- `topic`, `api_version`
- `resource_type`, `resource_id`, `resource_updated_at` NULL
- `triggered_at`, `received_at`
- `status` (`received` | `queued` | `processing` | `processed` | `failed` | `dead_lettered` | `skipped`)
- `attempts`, `last_error_code`, `last_error_safe_message`
- `correlation_id`, `processed_at`
- Unique `(provider, store_id, provider_delivery_id)`
- Index `(store_id, status, received_at)`, `(status, received_at)` for the sweeper

**`sync_runs`**
- `id`, `store_id`, `provider`
- `kind` (`initial` | `catch_up` | `backfill`)
- `status`, `started_at`, `finished_at`
- `cursor_checkpoint`, `records_read`, `records_written`
- `error_code`, `correlation_id`

**`audit_events`**
- `id`, `store_id`
- `actor_type`, `actor_ref` (Shopify staff user ID from the session where available)
- `action`, `entity_type`, `entity_id`
- `before JSONB`, `after JSONB`, `reason`
- `correlation_id`, `created_at`

### 6.3 Database rules

- Use `NUMERIC` for money everywhere; convert Stripe minor units at the ingestion boundary using a currency-exponent table.
- Store external IDs as strings, exactly as received.
- Every store-owned table has `store_id`. Consider composite foreign keys `(store_id, id)` for tenant consistency on link and case tables.
- JSONB holds evidence and parameters only, never as a replacement for typed columns, and never with personal data.
- Multi-row changes (ingest + state, link + case, action + audit) run in one transaction.
- The analytics database role has `SELECT` only, on an explicit list of tables (not `Session`, not `encrypted_secrets`).

---

## 7. Matching and reconciliation design

### 7.1 Recorded received (Shopify side)

For an order, take transactions where `status = success` and the gateway is in `paid_via_stripe_methods`:

```
recorded_received = Σ(sale + capture amounts) − Σ(refund amounts)
```

Authorisations and voids are ignored. If the matching transactions span more than one currency, set `recorded_currency = NULL` and raise `NEEDS_REVIEW`.

`in_scope = recorded transactions exist OR any payment_reference resolves to this order`.

The exact transaction fields (gateway value for manual payments, presentment versus shop currency, manual-method flag) must be verified against the current GraphQL schema and real dev-store orders. Record the findings in `docs/DECISIONS.md`.

### 7.2 Verified received (Stripe side)

Per payment, `verified_received = amount_captured − amount_refunded` (only for succeeded payments), in `currency`. Per order, sum over `active` links where currencies agree.

### 7.3 Reference extraction

When a payment, invoice or checkout session is stored, read references in this precedence:

1. PaymentIntent metadata (strong).
2. Checkout Session metadata (strong).
3. Invoice metadata (strong).
4. Invoice custom fields (medium).
5. Invoice description or memo (medium), matching the store's order-name pattern (e.g. `#\d+`, configurable prefix).

Only keys in `reference_metadata_keys` are read; other metadata is dropped. Values are trimmed and length-bounded, then normalised: `#1042`, `1042`, a numeric order ID, or `gid://shopify/Order/…`.

### 7.4 Resolution and links

- Resolve within the store only: by `order_name`, `order_number`, numeric ID or GID.
- **Strong reference resolving to exactly one order:** create an `active` link (`metadata_reference`).
- **Medium reference resolving to exactly one order:** create a `suggested` link (`text_reference`).
- **No reference, payment unlinked:** find orders with the same currency and amount equal to `verified_received`, created within ±`suggestion_window_days`, not already fully matched. Each becomes a `suggested` link (`amount_window`). Cap at 5.
- **Reference resolving to zero or many orders:** no link; a `NEEDS_REVIEW` finding is produced.
- **Rejected links** stay `rejected` and are not re-suggested while their `evidence_fingerprint` is unchanged.
- A system process never converts a suggestion into an active link. Only a user can.

### 7.5 Engine contract

```ts
interface EvidenceBundle {
  storeId: string;
  now: Date;
  settings: ReconSettings;
  orders: OrderEvidence[];        // in-scope orders in the group, with transactions and fulfilment/cancel state
  payments: PaymentEvidence[];    // payments in the group, with refunds and invoice state
  links: LinkEvidence[];          // active + suggested
  references: ReferenceEvidence[];// unresolved / ambiguous references
  freshness: { shopify: Date | null; stripe: Date | null };
}

interface Finding {
  caseType: CaseType;
  subjectKey: string;
  orderId?: string;
  paymentId?: string;
  severity: 'critical' | 'high' | 'medium' | 'info';
  amountAtRisk: Decimal | null;
  currency: string | null;
  messageParams: Record<string, string>;
  evidence: Record<string, unknown>;
  suppressedUntil?: Date;         // grace period not yet elapsed
}

function evaluate(bundle: EvidenceBundle): {
  findings: Finding[];
  orderStates: Record<string, OrderReconState>;
  paymentStates: Record<string, PaymentLinkState>;
};
```

`evaluate` is pure: no I/O, no clock other than `bundle.now`, no randomness. Every rule in PRD Section 8 is a separate function with its own unit tests. The output includes `rule_version` so a rule change can be traced.

### 7.6 Applying findings

Inside the reconciliation transaction:

| Situation | Action |
|---|---|
| Finding, no case | Insert `open`; `case_events: opened` |
| Finding, case `open` | Update severity, amount, evidence and `last_evaluated_at`; `updated` event only if the fingerprint changed |
| Finding, case `resolved` | Reopen; `reopened` |
| Finding, case `ignored`, same fingerprint | No change |
| Finding, case `ignored`, fingerprint changed | Reopen; `reopened` |
| No finding, case `open` | Resolve (`auto`); `auto_resolved` |
| Finding has `suppressedUntil` | No case yet; schedule a delayed reconcile at that time |
| Source stale | Keep the case; set `stale_sources`; the UI shows "may be out of date" |

### 7.7 Human actions

Each human action is one server action that runs in a transaction:
1. Authenticate.
2. Load the target with `store_id` scoping.
3. Validate the state transition.
4. Write the change.
5. Write an audit event.
6. Enqueue a scoped reconcile.

Actions:
- confirm suggestion;
- reject suggestion;
- manual link;
- unlink;
- ignore case (reason required);
- mark resolved;
- retry dead-lettered delivery.

---

## 8. Shopify integration

### 8.1 Bootstrap
Scaffold from the official React Router template (Shopify CLI, or the template repository when the CLI isn't available). Keep its auth, session and webhook patterns. Switch the Prisma datasource to PostgreSQL.

### 8.2 Authentication
- Template `authenticate.admin` on every embedded loader and action.
- Prisma session storage on PostgreSQL.
- No custom OAuth.
- Token encryption at rest in production per the deployment's capabilities.

### 8.3 Scopes
Expected: `read_orders` only. No customer, product or write scopes in the product app. Order data falls under Shopify's protected customer data rules even when no customer fields are requested. Verify current requirements for development stores early, because this can block order webhooks, and document the configuration in `docs/SHOPIFY_SETUP.md`.

The seeding script uses a **separate** development credential with write access to the dev store. It never ships in the product app's configuration.

### 8.4 GraphQL
- One pinned version.
- Typed operations, using codegen where practical.
- Request only the fields in PRD FR-014.
- Cursor pagination; respect `extensions.cost.throttleStatus`.
- Bounded retries on throttling and 5xx.
- Never log tokens or response bodies containing personal data.

### 8.5 Webhook subscriptions
Configure app-specific subscriptions in `shopify.app.toml`. Candidates:
- `orders/create`, `orders/updated`, `orders/cancelled`, `orders/paid`;
- `order_transactions/create`, `refunds/create`;
- `app/uninstalled`;
- mandatory compliance topics: `customers/data_request`, `customers/redact`, `shop/redact`.

Verify names and remove any that turn out to be redundant with `orders/updated`.

Compliance handling:
- `customers/data_request`: respond that no customer data is stored.
- `customers/redact`: no-op apart from an audit entry, since no customer data is stored.
- `shop/redact`: delete all store data.

### 8.6 Uninstall
`app/uninstalled`, in one transaction:
- mark the store `uninstalled`;
- delete sessions;
- set the Stripe connection to `disconnected`;
- delete encrypted secrets;
- cancel scheduled jobs for the store.

Order and case data is retained until `shop/redact`, or for at most the documented retention period, then deleted.

---

## 9. Stripe integration

### 9.1 Separation
- Stripe is an independent provider. A Shopify transaction is never assumed to be a Stripe object.
- Links are created only by `Matching`.

### 9.2 Credentials
- Restricted keys, test mode only in v1.
- Read permissions on: Invoices, PaymentIntents, Charges, Refunds, Checkout Sessions, Events, Account.
- Encrypted with AES-256-GCM using an app key from `APP_ENCRYPTION_KEY` (local) or a KMS-provided key (deployed). `key_version` supports rotation.
- Decrypted only inside the worker or server action that needs it; never logged.

### 9.3 Webhook endpoint
`POST /webhooks/stripe/:connectionId`:
1. Load the connection.
2. If it is missing or disconnected, return 404.
3. Decrypt the signing secret.
4. Verify against the raw body.
5. Check that the event's `livemode` matches the connection environment; reject a mismatch.
6. Insert the delivery (`provider_delivery_id = event.id`).
7. Enqueue and acknowledge.

### 9.4 Processing
By event type, fetch the canonical object:
- invoice events → retrieve the invoice, then its PaymentIntent if paid;
- PaymentIntent events → retrieve with the latest charge expanded;
- `checkout.session.completed` → retrieve the session, then its PaymentIntent;
- refund and charge events → retrieve the refund and its payment.

Upsert, extract references, then enqueue a scoped reconcile.

### 9.5 Provider adapter
```ts
interface PaymentProviderAdapter {
  provider: 'stripe';
  verifyWebhook(rawBody: Buffer, headers: Headers, secret: string): VerifiedEvent;
  fetchForEvent(event: VerifiedEvent, creds: Creds): Promise<ProviderObjects>;
  backfillPage(kind: ObjectKind, cursor: string | null, window: DateRange, creds: Creds): Promise<Page<ProviderObjects>>;
  extractReferences(objs: ProviderObjects, keys: string[]): RawReference[];
  toMinorUnits / fromMinorUnits(currency: string, ...): ...;
}
```
Stripe is the only implementation in v1. The domain model is provider-neutral, so another provider (e.g. PayPal invoices) could be added later.

---

## 10. Python reporting service

### 10.1 Purpose
Read-only aggregates and reports over reconciliation data, implementing the metric definitions in PRD Section 10 in one place. It does **not** match, decide cases, call providers or write to the database.

### 10.2 Endpoints
- `GET /health` — process alive.
- `GET /ready` — database reachable.
- `GET /v1/definitions` — metric definitions (name, formula, inclusions, currency rule).
- `GET /v1/summary?store_id&from&to` — open cases and amount at risk per currency and type, coverage, oldest open case, freshness.
- `GET /v1/aging?store_id` — open cases bucketed by age, per type and currency.
- `GET /v1/period-report?store_id&from&to` — period reconciliation report.
- `GET /v1/exports/cases.csv?store_id&...` — formula-safe CSV.

### 10.3 Rules
- Internal network only; shared service token (`REPORTING_SERVICE_TOKEN`) checked in constant time.
- Pydantic request and response models.
- Every query takes `store_id` as a bound parameter; no query runs without it.
- Date ranges bounded (maximum 366 days); store timezone applied to boundaries.
- Read-only database role.
- Query timeout of 5 seconds.
- Results are always grouped by currency.
- OpenAPI docs only in development.

### 10.4 Fallback
If the Python service proves disproportionately costly, move these queries into Node SQL and keep Python as a tested CLI report generator. Record the trade-off in an ADR.

---

## 11. Queues and background processing

| Queue | Job | Notes |
|---|---|---|
| `shopify-sync` | Initial and catch-up order sync | One active per store (BullMQ group / job ID) |
| `shopify-webhook` | Process a Shopify delivery | `jobId = delivery id` |
| `stripe-backfill` | Backfill a connection | Checkpointed |
| `stripe-webhook` | Process a Stripe delivery | `jobId = delivery id` |
| `reconcile` | Evaluate a scope | Delayed jobs for grace expiry; job ID `store:scope:dueAt` to collapse duplicates |
| `maintenance` | Sweeper (1 min), catch-up scheduler (30 min), store-wide reconcile (15 min), retention purge (daily) | Repeatable jobs |

**Job payload:** `{ storeId, correlationId, sourceType, sourceId, enqueuedAt }`. No secrets, no personal data.

**Worker rules:**
- Revalidate that the store is installed before working.
- Load everything else from the database.
- Every processor is idempotent.

**Retry policy:**
- Retry network errors, 429 and 5xx with exponential backoff plus jitter, bounded attempts.
- Do not retry invalid signatures, validation errors, 401/403 or missing permissions; mark `action_required` on the connection.
- Exhausted jobs become `dead_lettered`, with a safe error code and retry available in Activity.

---

## 12. Security architecture

### 12.1 Tenant isolation
- Store context comes only from the Shopify session (UI) or the verified webhook route (shop domain or Stripe connection).
- Repositories take a required `TenantContext` parameter; there are no unscoped query helpers.
- Jobs revalidate ownership of every record they load.
- Cross-tenant tests are release blockers.
- PostgreSQL row-level security is optional defence in depth, only if it is tested.

### 12.2 Secrets
- `.env` for local only; never committed; `.env.example` lists names only.
- Stripe credentials encrypted in the database.
- Shopify API secret and app encryption key come from the environment or a secret manager.
- Redaction in loggers covers keys matching `/(secret|token|key|authorization|password|whsec_|sk_|rk_)/i`.

### 12.3 Webhooks
- Verify against the raw body.
- Payload size limit (e.g. 1 MB).
- Check that Stripe `livemode` matches the connection.
- Never trust the shop or account in a payload before verification.
- Return 5xx if durable recording fails.

### 12.4 Rendering untrusted text
Stripe descriptions, memos and metadata values and Shopify order names are untrusted. They are rendered as text only (React escaping), length-bounded, and CSV-escaped on export.

### 12.5 Logging
Fields:
- `timestamp`, `level`, `service`, `env`;
- `correlation_id`, `store_id` (internal);
- `provider`, `delivery_id` / `job_id`;
- `operation`, `duration_ms`, `error_code`.

Never log tokens, keys, signing secrets, webhook bodies or personal data.

---

## 13. Failure modes

| Failure | Behaviour |
|---|---|
| Shopify throttled | Back off using throttle status; checkpoint; resume |
| Shopify outage | Keep local data; mark Shopify stale; cases show "may be out of date" |
| Stripe outage or revoked key | Connection becomes `degraded` / `action_required`; Shopify side keeps working; Stripe-dependent cases marked stale |
| Duplicate delivery | Unique insert; 200; no new work |
| Out-of-order delivery | Canonical fetch plus `updatedAt` guard |
| Invalid signature | 401; safe security log |
| Database down at webhook | 5xx so the provider retries |
| Redis down at webhook | Row committed, 200; sweeper enqueues later |
| Worker down | Deliveries pile up as `received` / `queued`; Integrations shows the backlog and its age |
| Missed webhook | Catch-up sync and store-wide reconcile recover it |
| Python down | Case list and details work; summary shows "temporarily unavailable" |
| Uninstall | Disconnect, delete secrets, retain then erase per policy |
| Partial sync or backfill | Visible partial state; resume from checkpoint |

---

## 14. Observability and operations

### 14.1 Health
- Node `/healthz` (alive) and `/readyz` (database and Redis reachable).
- Python `/health` and `/ready`.
- No internal detail exposed publicly.

### 14.2 Metrics to track
- Deliveries received, verified, rejected and processed, per provider.
- Processing latency.
- Queue depth and oldest job age.
- Retries and dead letters.
- GraphQL cost and throttle waits.
- Sync and backfill durations.
- Reconcile job duration.
- Open cases by type.
- Python latency and errors.

### 14.3 Merchant versus developer views
- **Merchant:** connection status, freshness, plain error, next action.
- **Developer and support:** correlation ID, delivery or event ID, attempts, error code, logs.

---

## 15. Deployment

### 15.1 Local
`docker compose up` starts PostgreSQL, Redis and the Python service. Then:
- `npm run dev` runs `shopify app dev`, which provides the tunnel;
- `npm run worker` starts the worker;
- `stripe listen --forward-to <tunnel>/webhooks/stripe/<connectionId>` forwards Stripe events.

Never hardcode tunnel URLs.

### 15.2 Production-shaped
Containers:
- web;
- worker;
- Python.

Infrastructure:
- managed PostgreSQL with backups;
- managed Redis;
- secret manager;
- HTTPS ingress;
- migrations as a controlled release step;
- central logs;
- a backlog alert.

The hosting provider and its cost are decided after the app is stable. Do not invent a budget.

---

## 16. Testing architecture

Test layers:
1. **Unit:** each reconciliation rule; reference extraction and resolution; recorded and verified amounts; minor units; case application table (Section 7.6); redaction; CSV escaping; retry classification.
2. **Contract:** Shopify GraphQL and Stripe adapters against recorded fixtures (`tests/fixtures`).
3. **Integration:** real PostgreSQL and Redis (Docker / CI service containers): migrations, repositories, webhook routes end to end with signed fixtures, sweeper, dead-lettering, reconcile jobs, tenant isolation.
4. **Scenario suite:** load each PRD Section 16 scenario into the database and assert the exact set of cases and states. This is the primary regression guard.
5. **Python:** pytest against a seeded database, covering store scoping, currency grouping, date boundaries and CSV safety.
6. **E2E:** Playwright against the app with a seeded store (outside Shopify Admin where the embedded context can't be automated), covering the PRD journeys.
7. **Live verification (manual, documented):** real dev store and Stripe test account per `docs/DEMO_SCRIPT.md`. Until performed, label it "configured, not live-verified".

All PRD Section 15 edge cases must map to at least one test. Keep the mapping table in `docs/IMPLEMENTATION_STATUS.md`.

---

## 17. Development sequence

Work in vertical slices, with tests in every phase.

| Phase | Content | Done when |
|---|---|---|
| 0 Recon | Inspect environment; create `DECISIONS.md` and `IMPLEMENTATION_STATUS.md` | Tooling verified, ADR stubs exist |
| 1 Foundation | Template on PostgreSQL, Docker Compose, worker entry, health, logging, CI | Clean clone → app and worker run; CI green |
| 2 Thin slice | Store tenant, `orders` + `order_transactions`, bounded sync, `orders/updated` through inbox → queue → canonical fetch, basic Orders page | One webhook visibly updates an order; duplicate-safe |
| 3 Shopify complete | All topics, sweeper, dead-letter, catch-up sync, uninstall/erasure, in-scope classification, Activity | Release 2 exit met |
| 4 Stripe | Connection UI, encryption, per-connection webhooks, backfill, all object types, Payments page | Release 3 exit met |
| 5 Reconciliation | References, links, suggestions, engine, cases, actions, audit, home and case detail, scenario suite | All PRD Section 16 scenarios pass |
| 6 Reporting | Python service, summary/aging/report/CSV, degraded state, Integrations page | Release 5 exit met |
| 7 Hardening | Security review, outage tests, seed/reset scripts, runbook, demo script, ADRs | PRD Section 17 checklist |

---

## 18. Agent working protocol

### 18.1 At the start of each session
1. Read `PRD.md`, `ARCHITECTURE.md`, `IMPLEMENTATION_STATUS.md` and `DECISIONS.md`.
2. Check `git status` and recent commits.
3. Check scripts, migrations and tests.
4. Pick the highest-priority unblocked task; write its acceptance criteria into the status file.
5. Never re-scaffold an existing project.

### 18.2 For each task
Plan small, then implement, add tests, format, lint, typecheck, run targeted and relevant full suites, review the diff for tenant and secret regressions, and update docs and status. On failure, diagnose the root cause; never weaken a test to pass.

### 18.3 Evidence required to mark a task complete
Record:
- files changed;
- migrations added;
- tests added;
- exact commands run and their results;
- external setup needed;
- limitations;
- the next task.

### 18.4 External blockers
If an account, credential, dev store, tunnel or approval is unavailable:
- build the adapter with contract tests and fixtures;
- label it "configured, not live-verified";
- document the manual step;
- continue with other work.

Never fabricate a successful connection.

### 18.5 Stop and ask only when
- a credential or account must be supplied;
- a destructive action needs approval;
- a material product decision can't be inferred;
- the specs conflict with no reversible default;
- a platform approval is required.

---

## 19. Architecture decision records

Create these in `docs/DECISIONS.md`. Each records context, decision, alternatives, consequences and date.

- ADR-001 Official Shopify React Router template.
- ADR-002 Prisma on PostgreSQL as sole schema owner; Python read-only role.
- ADR-003 Node owns auth, webhook ingress, matching, reconciliation and cases.
- ADR-004 BullMQ as the only queue.
- ADR-005 Python is a read-only reporting service.
- ADR-006 Product positioning: Shopify ↔ Stripe reconciliation; general KPIs and marketing deferred.
- ADR-007 Evidence levels; no automatic link without a strong reference.
- ADR-008 Notify-then-fetch webhooks; payload bodies not retained.
- ADR-009 Durable inbox + sweeper instead of failing on Redis outage.
- ADR-010 Per-connection Stripe webhook endpoint for tenant resolution.
- ADR-011 Restricted test-mode Stripe keys in v1; Connect OAuth deferred.
- ADR-012 No customer data stored.
- ADR-013 Deterministic, pure reconciliation engine with stable case identity.
- ADR-014 Demo data created in real test systems via a separate seeding credential.
- ADR-015 Pinned Shopify and Stripe API versions (with chosen versions and review date).

---

## 20. External documentation to verify during implementation

Official documentation is the authority; re-check versions and examples when implementing:
- Shopify app templates and React Router package: https://shopify.dev/docs/api/shopify-app-react-router/latest
- Shopify app scaffolding: https://shopify.dev/docs/apps/build/scaffold-app
- Shopify authentication: https://shopify.dev/docs/apps/build/authentication-authorization
- Shopify webhooks (verification, delivery, troubleshooting): https://shopify.dev/docs/apps/build/webhooks
- Shopify privacy compliance webhooks and protected customer data: https://shopify.dev/docs/apps/build/privacy-law-compliance
- Shopify GraphQL Admin API (Order, OrderTransaction): https://shopify.dev/docs/api/admin-graphql
- Stripe webhooks: https://docs.stripe.com/webhooks
- Stripe restricted keys: https://docs.stripe.com/keys
- Stripe Invoices, PaymentIntents, Checkout Sessions, Refunds: https://docs.stripe.com/api
- Stripe metadata: https://docs.stripe.com/metadata
- Stripe currency minor units: https://docs.stripe.com/currencies

If a URL has moved, find the official equivalent. Do not rely on third-party posts for security-sensitive code.

---

## 21. Architecture acceptance criteria

- [ ] Official template retained; Prisma on PostgreSQL.
- [ ] Framework-supported auth and session storage.
- [ ] Shopify and Stripe API versions pinned once.
- [ ] Tenant context resolved server-side everywhere, including webhooks and jobs.
- [ ] Sync paginated, bounded, restartable; catch-up sync running.
- [ ] Shopify HMAC and Stripe signatures verified on raw bodies.
- [ ] Durable inbox before acknowledgement; sweeper recovers enqueue failures.
- [ ] Canonical fetch and `updatedAt` guard; payload bodies not retained.
- [ ] Retry, dead-letter and manual retry implemented.
- [ ] Stripe credentials encrypted; only test-mode restricted keys accepted.
- [ ] Matching follows evidence levels; no auto-link without a strong reference.
- [ ] Engine is pure and deterministic; cases have stable identity and full history.
- [ ] Every human action audited.
- [ ] Money decimal-safe and currency-grouped everywhere.
- [ ] Python service is read-only, scoped and optional to the core workflow.
- [ ] No customer data stored; logs redacted.
- [ ] Tenant-isolation and scenario suites pass.
- [ ] Health checks, correlation IDs and runbooks exist.
- [ ] Local setup and CI reproducible.
- [ ] Limitations and external blockers documented honestly.
