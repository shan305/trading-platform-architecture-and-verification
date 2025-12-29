# System Flows

## 1. Order Placement to Execution

This section describes the end-to-end flow from user intent to committed financial state.

### 1.1 Order Intake

1. Client submits an order request.
2. API layer authenticates and authorizes the request.
3. Rate limiting and request validation are applied.
4. Correlation identifier is assigned.
5. Order management service:

   * Checks operational kill switches for order placement.
   * Validates order parameters and intent.
   * Resolves user and portfolio context.
   * Persists the order with initial state.
   * Records audit entry.

At this point, no execution has occurred.

---

### 1.2 Pre-Trade Capital and Margin Reservation

1. Capital requirements are calculated for the order.
2. Available funds are computed from authoritative ledger entries.
3. If sufficient capital exists:

   * A reservation entry is appended to the funds ledger.
4. If insufficient capital exists:

   * The order is rejected.
   * No state is committed.

Reservation occurs within a transactional boundary to prevent race conditions.

---

### 1.3 Order Routing

The order is routed based on its type:

* Market and limit orders are routed to the in-memory order book.
* Stop-family orders are registered with the trigger engine.
* Bracket orders create an entry order and register dependent legs in a pending state.

Routing decisions do not bypass risk or execution controls.

---

### 1.4 Matching

1. The matching engine processes the order in the relevant order book.
2. Price-time priority rules are applied deterministically.
3. A list of match results is produced.
4. No database writes occur during matching.

The matching engine produces intent only.

---

### 1.5 Execution Application

Execution application is the only point where financial state mutates.

1. A database transaction is opened.
2. Kill switches for execution are evaluated.
3. For each match:

   * Taker and maker portfolios are loaded.
   * Trade fills are computed.
   * Positions are updated.
   * Funds ledger entries are appended.
   * Fees are applied.
   * Order states are updated.
   * Audit records are written.
4. Outbox events are enqueued.
5. The transaction is committed atomically.

If any step fails, the transaction is rolled back in full.

---

### 1.6 Post-Trade Processing

After commit:

* Settlement instructions are created.
* Margin reservations are resized or released.
* WebSocket notifications are sent on a best-effort basis.
* Events remain durable in the outbox for asynchronous delivery.

Execution correctness does not depend on downstream consumers.

---

## 2. Event Propagation

### 2.1 Outbox Write

1. Domain events are serialized during the execution transaction.
2. Events are persisted to the outbox table with pending status.
3. Events share the same commit boundary as business state.

---

### 2.2 Outbox Publishing

1. A scheduled publisher reads pending outbox entries in order.
2. Each event is published to the message broker.
3. Successful publication updates the event status.
4. Failures are recorded for retry.

Event delivery failures do not affect financial correctness.

---

### 2.3 Read-Side Consumption

1. Consumers receive events asynchronously.
2. Each consumer updates a specific projection.
3. Processing is idempotent.
4. Kill switches are enforced on consumers if required.

Read models are eventually consistent by design.

---

## 3. Settlement Lifecycle

### 3.1 Instruction Creation

1. Trade execution triggers settlement instruction creation.
2. Instructions include trade reference, portfolio, quantity, and settlement date.
3. Instructions are persisted as pending.

Settlement state is explicit and durable.

---

### 3.2 Scheduled Settlement Processing

1. A scheduled processor scans due instructions.
2. Instructions progress through defined states.
3. Cash and holding availability is updated.
4. Settlement completion events are emitted.

Settlement does not mutate execution history.

---

## 4. Corporate Actions

### 4.1 Declaration

1. Corporate action is declared with effective date and parameters.
2. Action is persisted and audited.

---

### 4.2 Application

1. A scheduled processor selects actions that have become effective.
2. All affected portfolios are identified.
3. The action is applied deterministically per portfolio.
4. Application is recorded with idempotency guarantees.
5. Funds or positions are updated through ledger entries.
6. Events and audit records are emitted.

Corporate actions do not rewrite historical execution records.

---

## 5. Stop Order Activation

### 5.1 Registration

1. Stop-family orders are persisted with pending trigger state.
2. Orders are registered with the trigger engine.

---

### 5.2 Trigger Evaluation

1. Market data updates are received.
2. Trigger conditions are evaluated against current prices.
3. When conditions are met:

   * Order state transitions to triggered.
   * Order is converted to an executable type.

---

### 5.3 Execution

Triggered orders enter the normal routing and execution flow.
No special execution paths exist.

---

## 6. Recovery and Reconciliation

### 6.1 Startup Recovery

On startup:

1. In-memory order books are reconstructed from pending orders.
2. Stop orders are re-registered with the trigger engine.
3. No durable state is modified.

---

### 6.2 Deterministic Replay

Replay is used to verify derived state.

1. Snapshot current positions.
2. Rebuild positions from execution records.
3. Compare results.
4. Raise alerts on divergence.

Replay is deterministic and repeatable.

---

### 6.3 Scheduled Reconciliation

Periodic jobs perform:

* Position verification.
* Ledger consistency checks.
* Order book sanity checks.
* Report generation.

Discrepancies are surfaced explicitly.

---

## 7. Kill Switch Enforcement

1. Kill switches are activated administratively.
2. Enforcement occurs at:

   * Order intake.
   * Execution application.
   * Event consumption.
3. Violations result in immediate rejection.
4. All actions are audited.

Kill switches prevent damage propagation during incidents.

---

## 8. Audit Flow

1. Security and business-critical actions generate audit records.
2. Audit entries are appended in strict order.
3. Records are cryptographically chained.
4. Verification can be performed independently.
5. Older records are archived without breaking integrity.

Audit correctness is independent of operational logging.

---

## 9. Flow Guarantees

Across all flows, the system guarantees:

* Atomic financial state changes.
* Deterministic execution ordering.
* No dependence on asynchronous delivery.
* Explicit lifecycle transitions.
* Recoverability from durable records.
* Verifiable audit trails.

