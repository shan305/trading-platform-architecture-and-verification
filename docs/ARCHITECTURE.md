# System Architecture

## 1. Purpose

This document defines the authoritative architecture of the trading backend.
It describes how the system is structured, where authority resides, and how correctness is enforced under concurrency and failure.

This is not a conceptual design. It reflects an implemented architecture with explicit boundaries, invariants, and operational controls.

---

## 2. Architectural Goals

The architecture is designed to achieve the following goals:

* Deterministic execution of financial operations
* Strong capital safety under concurrent load
* Clear separation between authoritative and derived state
* Explicit and observable state transitions
* Recoverability through replay and reconciliation
* Operational control during incidents
* Verifiable auditability

Performance is important, but correctness takes precedence.

---

## 3. High-Level Structure

The system is structured around a strict separation of concerns:

1. Command and execution path
2. In-memory matching and triggering
3. Transactional accounting and state mutation
4. Asynchronous event propagation
5. Read-side materialization
6. Operational and audit subsystems

Each layer has a single responsibility and clear authority.

---

## 4. Authority Boundaries

### 4.1 Write-Side Authority

The write side is the sole authority for all financial effects.

Authoritative data includes:

* Orders and order state transitions
* Trade executions and fills
* Funds ledger entries
* Margin and capital reservations
* Settlement instructions
* Audit records

All authoritative changes occur within explicit transactional boundaries.

### 4.2 Read-Side Derivation

Read models are derived asynchronously from committed events.

Examples include:

* Portfolio snapshots
* Position views
* PnL summaries
* Trade history views

Read models are never used to infer or reconstruct authoritative state during execution.

If a required read model is unavailable, execution fails deterministically.

---

## 5. Core Components

### 5.1 API and Trust Boundary

The API layer forms a strict trust boundary.

Responsibilities:

* Authentication and authorization
* Request validation and normalization
* Rate limiting and abuse protection
* Correlation identifier assignment

No trading or accounting logic is implemented in the API layer.

---

### 5.2 Order Management and Routing

Order intake is handled by a dedicated orchestration service.

Responsibilities:

* Validate order intent and parameters
* Enforce operational kill switches
* Perform pre-trade capital checks
* Persist initial order state
* Route orders to the appropriate execution path

Only this layer is allowed to create or reject orders.

---

### 5.3 Matching Engine

The matching engine is an in-memory component.

Characteristics:

* Order books partitioned per instrument
* Deterministic price-time priority matching
* Single-threaded per book to ensure ordering
* No persistence or side effects

The matching engine produces match results only. It never mutates durable state.

---

### 5.4 Stop and Trigger Engine

Stop-family orders are handled outside the matching engine.

Responsibilities:

* Register pending trigger orders
* Observe market data updates
* Detect trigger conditions
* Convert triggered orders into executable orders
* Route triggered orders through the standard execution path

Triggering does not bypass risk, execution, or accounting controls.

---

## 6. Execution and Accounting Pipeline

### 6.1 Transactional Execution

All financial effects are applied within a single database transaction.

This includes:

* Trade fills
* Order state transitions
* Position updates
* Funds ledger entries
* Margin reservation adjustments
* Audit log entries
* Outbox events

If any step fails, the entire transaction is rolled back.

No partial state is ever committed.

---

### 6.2 Capital and Margin Reservation

Capital constraints are enforced using explicit reservations.

Key properties:

* Reservations are recorded as append-only ledger entries
* Capital availability is computed from authoritative records
* Checks occur inside the transaction boundary
* Concurrency is handled through database-level serialization

This prevents time-of-check time-of-use races and over-commitment.

---

### 6.3 Append-Only Accounting

Financial state is represented as immutable deltas.

Characteristics:

* No balance fields are updated in place
* Corrections are represented as compensating entries
* Idempotency is enforced via unique correlation keys
* Full history is preserved

This enables deterministic replay and independent verification.

---

## 7. Event Boundary and Asynchrony

### 7.1 Transactional Outbox

All asynchronous effects are emitted via a transactional outbox.

Properties:

* Outbox records are written in the same transaction as business state
* Publishing is performed asynchronously
* Failures in event delivery do not affect correctness
* Events can be retried safely

This decouples financial correctness from message delivery.

---

### 7.2 Event Consumers

Consumers build and maintain read-side projections.

Properties:

* Idempotent processing
* Ordered consumption where required
* Kill switch enforcement
* Independent scalability

Consumers do not participate in execution decisions.

---

## 8. Settlement and Post-Trade Processing

Settlement is modeled as an explicit lifecycle.

Responsibilities:

* Create settlement instructions on trade execution
* Track pending versus settled state
* Release holds when settlement completes
* Emit settlement events

Settlement is not inferred implicitly from execution state.

---

## 9. Corporate Actions

Corporate actions are treated as durable domain facts.

Properties:

* Declared and applied explicitly
* Idempotent application per portfolio
* Fully auditable
* Integrated with accounting and ledger systems

Actions such as splits and dividends do not mutate history silently.

---

## 10. Recovery and Reconciliation

### 10.1 Startup Recovery

On startup, the system can reconstruct volatile state:

* Rebuild in-memory order books
* Re-register pending stop orders

Durable state remains the source of truth.

---

### 10.2 Deterministic Replay

Derived state can be rebuilt from authoritative records.

Process:

* Snapshot current derived state
* Reconstruct state from ledger and execution records
* Compare results
* Detect divergence

Replay is used for validation, recovery, and incident analysis.

---

## 11. Operational Controls

### 11.1 Kill Switches

Kill switches are first-class operational controls.

They can block:

* Order placement
* Execution application
* Event processing

Kill switches are enforced inside execution paths, not only at the API edge.

---

### 11.2 Observability

The system provides:

* Structured logging
* Correlation identifiers
* Explicit audit records
* Deterministic ordering of events

Operational visibility is designed in, not bolted on.

---

## 12. Audit Architecture

Audit logging is separate from operational logging.

Properties:

* Append-only records
* Cryptographic chaining
* Actor attribution
* Correlation tracing
* Deterministic ordering

Audit logs are designed for forensic and compliance use, not debugging.

---

## 13. Architectural Invariants

The architecture enforces the following invariants:

* Matching logic never persists state
* Financial effects are atomic
* Capital availability never becomes negative
* Execution does not depend on asynchronous delivery
* Derived state is rebuildable
* Failures result in rejection, not corruption

Violating any of these invariants requires architectural review.

---

## 14. Summary

This architecture prioritizes correctness, auditability, and recoverability.

It deliberately trades some throughput and complexity for deterministic behavior, clear authority boundaries, and verifiable safety guarantees. The result is a system that fails loudly, recovers cleanly, and can be reasoned about under real-world concurrency and operational stress.

