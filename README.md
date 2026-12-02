# Transaction Monitoring System

> **Step 0 — documentation only.** This README defines the initial design for a planned transaction monitoring service; it does not claim that the service is implemented. The target stack is Java 17, Spring Boot 3.x, and PostgreSQL 16. Application implementation is future work and is intentionally out of scope for Step 0.

## Problem, goals, and non-goals

Card-payment systems need to identify transactions that merit timely human review. The planned service accepts transaction events, evaluates a small set of explicit fraud signals, and records reviewable alerts without changing or rejecting the underlying payment.

**Goals**

- Accept transaction events reliably and make retries safe through idempotency.
- Evaluate the agreed amount, velocity, location, and duplicate signals.
- Persist transactions and generated alerts consistently.
- Let operators inspect alerts and move them through the agreed status workflow.
- Keep decisions explainable: each alert identifies its rule and relevant evidence.

**Non-goals for the initial system**

- Authorizing, declining, settling, or reversing payments.
- Machine-learning scoring, customer risk profiles, or configurable rule authoring.
- Authentication/authorization design, a user interface, message-broker integration, or deployment to a specific cloud.
- Storing or processing raw card numbers. Use a provider-issued card token or other non-sensitive card reference.
- Any fraud threshold beyond the four explicitly listed in [Fraud rules](#fraud-rules-and-thresholds).

## Technology stack

| Technology | Planned use |
|---|---|
| Java 17 | Runtime and language |
| Spring Boot 3.x | Application and REST API |
| PostgreSQL 16 | Persistent transaction and alert storage |
| Maven | Build and dependency management |
| Flyway | Versioned database migrations |
| Spring Data JPA / Hibernate | Persistence mapping |
| Docker | Local/deployment containerization |
| JUnit 5, Mockito, Testcontainers | Unit, service, and PostgreSQL-backed integration tests |

These are target requirements. No application code or build configuration is part of this Step 0 repository content.

## Architecture

```mermaid
flowchart LR
    Client[Transaction producer / operator] --> Controller[REST controllers]
    Controller --> Service[Application services]
    Service --> Rules[Fraud rule evaluators]
    Service --> Repository[Repositories]
    Rules --> Service
    Repository --> DB[(PostgreSQL 16)]
    Flyway[Flyway migrations] --> DB
```

Initial package structure (a proposed design choice):

```text
com.example.transactionmonitoring
├── controller/   # HTTP endpoints and request/response mapping
├── service/      # Use cases and transaction boundaries
├── rules/        # Independent fraud rule evaluation
├── repository/   # Spring Data persistence interfaces
├── entity/       # JPA Transaction and Alert entities
├── dto/          # Validated API request/response types
└── exception/    # Error types and centralized API error mapping
```

## Initial data model

The following fields, names, precision, and indexes are **initial design choices** to make the first implementation concrete; they can be revised before implementation. Store timestamps as timezone-aware instants in UTC. Amounts use `NUMERIC`, not floating-point. Card references must be tokenized/pseudonymous and must never contain a PAN or CVV.

### `transactions`

| Column | Initial type / rule |
|---|---|
| `id` | `UUID` primary key |
| `idempotency_key` | `VARCHAR(128)`, non-null, unique |
| `card_reference` | `VARCHAR(128)`, non-null; token/reference only |
| `merchant_reference` | `VARCHAR(128)`, non-null |
| `amount` | `NUMERIC(19,4)`, non-null, greater than zero |
| `currency` | `CHAR(3)`, non-null |
| `occurred_at` | `TIMESTAMPTZ`, non-null |
| `latitude`, `longitude` | Nullable numeric coordinates; when present, latitude is in [-90, 90] and longitude in [-180, 180] |
| `created_at` | `TIMESTAMPTZ`, non-null |
| `version` | `BIGINT`, non-null; JPA `@Version` |

Constraints: primary key on `id`; unique constraint on `idempotency_key`; positive amount; coordinate range checks, with latitude and longitude either both supplied or both absent. Initial indexes: `(card_reference, occurred_at)` for velocity/location lookups and `(card_reference, merchant_reference, amount, occurred_at)` for duplicate lookups. Index selection is an initial design choice and should be validated against query plans.

### `alerts`

| Column | Initial type / rule |
|---|---|
| `id` | `UUID` primary key |
| `transaction_id` | `UUID`, non-null foreign key to `transactions.id` |
| `rule_code` | `VARCHAR(40)`, non-null |
| `status` | `VARCHAR(24)`, non-null; starts as `OPEN` |
| `evidence` | `JSONB`, non-null; concise rule-specific facts, no sensitive card data |
| `created_at`, `updated_at` | `TIMESTAMPTZ`, non-null |
| `version` | `BIGINT`, non-null; JPA `@Version` |

Constraints: foreign key to the transaction; unique `(transaction_id, rule_code)` to prevent duplicate alerts for the same transaction/rule; check constraint limiting status to `OPEN`, `ACKNOWLEDGED`, `RESOLVED`, or `FALSE_POSITIVE`. Initial indexes: `(status, created_at)` for operator queues and `(transaction_id)` for transaction detail. These schema details are initial design choices, not implemented migrations.

## API (initial proposal)

The endpoint shapes below are initial design choices for a JSON REST API; they are not implemented contracts.

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/api/v1/transactions` | Ingest a transaction; requires `Idempotency-Key` header |
| `GET` | `/api/v1/transactions/{transactionId}` | Retrieve a transaction and its alert summary |
| `GET` | `/api/v1/alerts?status=OPEN` | List alerts, optionally filtered by status |
| `GET` | `/api/v1/alerts/{alertId}` | Retrieve alert details and evidence |
| `PATCH` | `/api/v1/alerts/{alertId}/status` | Apply an allowed status transition |
| `GET` | `/actuator/health` | Health endpoint (if Actuator is included) |

Example transaction request:

```http
POST /api/v1/transactions
Idempotency-Key: provider-event-7f2a
Content-Type: application/json

{
  "cardReference": "tok_card_123",
  "merchantReference": "merchant_42",
  "amount": 12500.00,
  "currency": "USD",
  "occurredAt": "2026-12-02T04:00:00Z",
  "latitude": 40.7128,
  "longitude": -74.0060
}
```

Example accepted response (`201 Created`):

```json
{
  "transactionId": "f4cba20e-e28a-4a6b-a39e-97e95a8ea72a",
  "idempotentReplay": false,
  "alerts": [
    {
      "alertId": "a5123ebd-8dd5-4de0-abd3-3261a21c0859",
      "ruleCode": "HIGH_AMOUNT",
      "status": "OPEN"
    }
  ]
}
```

Example status request and response:

```http
PATCH /api/v1/alerts/a5123ebd-8dd5-4de0-abd3-3261a21c0859/status
Content-Type: application/json

{ "status": "ACKNOWLEDGED" }
```

```json
{
  "alertId": "a5123ebd-8dd5-4de0-abd3-3261a21c0859",
  "status": "ACKNOWLEDGED",
  "version": 1
}
```

Validation errors should use a consistent 4xx response; an unknown resource returns 404, an invalid status transition returns 409, and an optimistic-lock conflict returns 409. Exact error-body fields are an initial design choice. A repeated idempotency key with the same request should return the original result; reusing the key for a different request should return 409.

## Fraud rules and thresholds

Evaluate these exact baseline thresholds; do not silently tune or add fixed thresholds:

| Rule | Trigger |
|---|---|
| **HighAmount** | Transaction amount **≥ $10,000** |
| **Velocity** | **>5 transactions per card in 10 minutes** (i.e. the sixth or later transaction in the applicable rolling window) |
| **GeoMismatch** | **>500 km within 1 hour** between transactions for the same card when both have coordinates |
| **Duplicate** | Same card, merchant, and amount within **5 minutes** |

The time window is evaluated against transaction `occurred_at` values, using UTC instants. Currency handling for the dollar-denominated HighAmount rule must be clarified before implementation if non-USD amounts are accepted; do not treat unlike currencies as directly comparable. Geospatial distance calculation and boundary inclusivity above are initial implementation details, while the listed comparison operators and thresholds are the agreed baseline.

## Integrity and transaction-processing rules

1. Require an idempotency key for ingestion. Persist its unique constraint in the database; a retry with a matching payload must not create another transaction or duplicate alerts. A key reused with a different payload is a conflict.
2. Save the transaction and all alerts produced for it atomically in one database transaction. If persistence fails, neither a partial transaction nor partial alert set should remain.
3. Enforce uniqueness in the database, not only in application checks: idempotency key on transactions and `(transaction_id, rule_code)` on alerts.
4. Use JPA `@Version` optimistic locking on mutable entities. Reject stale updates with a conflict; do not silently overwrite another operator's change.
5. Enforce this alert workflow exactly: `OPEN → ACKNOWLEDGED → RESOLVED` or `OPEN → ACKNOWLEDGED → FALSE_POSITIVE`; direct `OPEN → RESOLVED` and `OPEN → FALSE_POSITIVE` are also allowed. No other transitions are allowed. Terminal states have no outgoing transitions.
6. Normalize all event and audit timestamps to UTC instants; validate required fields and coordinate ranges at the API boundary and in database constraints where practical.
7. Never log or persist raw card numbers, CVVs, authentication secrets, or unnecessary personal data. Keep evidence limited to fields needed to explain a rule.

## Coding standards and rules you must follow

- Use Java 17 language features and the agreed Spring Boot 3.x / PostgreSQL 16 stack; keep dependencies managed through Maven.
- Keep controllers focused on HTTP concerns; put use-case behavior and transaction boundaries in services; keep rule evaluation isolated under `rules/`.
- Use request/response DTOs rather than exposing JPA entities. Validate inputs and return explicit, consistent errors; do not swallow exceptions or report false success.
- Use `BigDecimal` for monetary amounts and an explicit currency code. Never use `float` or `double` for money.
- Use timezone-aware UTC instants for event and audit times. Do not compare timestamps after dropping timezone information.
- Keep persistence invariants in database migrations and constraints as well as application validation. Use Flyway for all schema changes; do not rely on Hibernate schema creation in production.
- Make transaction ingestion idempotent and save each transaction with its generated alerts atomically. Handle unique-key races safely.
- Implement exactly the four fraud rules and thresholds listed above; do not add or alter product thresholds without an explicit decision.
- Enforce only the documented alert transitions and optimistic locking. Do not allow arbitrary status assignment.
- Avoid sensitive cardholder data in storage, API responses, logs, test fixtures, and alert evidence; use tokenized references.
- Write focused JUnit 5 tests; use Mockito for isolated unit tests and Testcontainers for PostgreSQL integration tests. Verify threshold boundaries, retry behavior, persistence constraints, and status transitions.
- Keep configuration externalized; do not commit secrets. Make Docker and local-run instructions reproducible from a clean checkout.
- Keep changes scoped, readable, and documented; do not claim planned features or test results as completed until verified.

## How to run and test

**Step 0 status:** this repository contains documentation only; the transaction-monitoring application and its target stack have not been built. The commands below describe the intended workflow after implementation and do not indicate that the application currently runs.

Once the planned application and its configuration are implemented, the intended commands are:

```bash
# Start the planned PostgreSQL 16 dependency using the future Docker setup.
docker compose up -d postgres

# Apply Flyway migrations, run tests, and package the application.
./mvnw verify

# Run locally with the configured PostgreSQL connection.
./mvnw spring-boot:run
```

The Step 0 verification attempt is recorded in [PROGRESS.md](PROGRESS.md).

## Seven-day implementation plan

Each day is a planned checklist, not a claim of completed work.

| Day | Checklist |
|---|---|
| **1 — Foundation** | [ ] Confirm scope and API decisions; [ ] align Maven dependencies and Java/Spring Boot target; [ ] add externalized PostgreSQL configuration and Docker setup |
| **2 — Schema** | [ ] Add Flyway migrations for transactions and alerts; [ ] implement JPA entities, constraints, indexes, and `@Version`; [ ] verify schema with PostgreSQL |
| **3 — Ingestion** | [ ] Add transaction DTOs and validation; [ ] implement idempotent ingestion and atomic persistence; [ ] test retries and conflicting keys |
| **4 — Fraud rules** | [ ] Implement the four agreed rules; [ ] test exact threshold/window boundaries; [ ] persist per-rule evidence and alerts |
| **5 — Alert operations** | [ ] Add alert query/detail endpoints; [ ] implement only the allowed status transitions; [ ] test stale updates and invalid transitions |
| **6 — Verification** | [ ] Add Testcontainers integration coverage; [ ] test API error behavior and database constraints; [ ] run `./mvnw verify` |
| **7 — Finish** | [ ] Review security/data minimization and documentation; [ ] run full verification from a clean checkout; [ ] summarize known limitations and next steps |
