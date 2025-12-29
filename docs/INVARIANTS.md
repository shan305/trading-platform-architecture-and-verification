# System Invariants

## 1. Purpose

This document defines the invariants that must hold at all times for the system to be considered correct.

These invariants are independent of implementation details. They express required safety properties of execution, accounting, authorization, and recovery. Any change that risks violating an invariant requires explicit architectural review.

---

## 2. Authority Invariants

### 2.1 Single Write Authority

All financial state transitions must occur through the write-side execution pipeline.

* No component outside the execution path may mutate orders, positions, funds, or settlements.
* Read models and consumers are strictly non-authoritative.
* In-memory components never write durable state.

Violation of this invariant introduces ambiguity and non-determinism.

---

### 2.2 Explicit State Transitions

All state changes must be explicit and observable.

* Orders move through defined lifecycle states only.
* Settlement and corporate action states are persisted.
* Implicit or inferred transitions are not permitted.

Hidden transitions make verification impossible.

---

## 3. Execution Invariants

### 3.1 Atomic Execution

All financial effects of a trade must be applied atomically.

* Order state updates
* Trade fills
* Position changes
* Funds ledger entries
* Margin adjustments
* Audit records
* Outbox events

Either all effects commit together or none do.

Partial execution is forbidden.

---

### 3.2 Deterministic Ordering

Given the same sequence of inputs, the system must produce the same results.

* Matching follows deterministic price-time rules.
* Execution applies matches in a stable order.
* Replay produces identical derived state.

Non-determinism invalidates verification.

---

## 4. Capital Safety Invariants

### 4.1 No Over-Commitment

The system must never commit a state in which required capital exceeds available capital.

* Capital availability is computed from authoritative ledger entries.
* Reservations occur inside transactional boundaries.
* Concurrent orders cannot bypass checks.

This invariant prevents negative balances and hidden leverage.

---

### 4.2 Reservation Integrity

Capital reservations must reflect actual outstanding risk.

* Reservations are recorded as immutable ledger entries.
* Releases are explicit and compensating.
* Stale reservations are not silently ignored.

Reservation drift is considered a correctness defect.

---

## 5. Accounting Invariants

### 5.1 Append-Only Financial Records

Financial history must be immutable.

* Ledger entries are never updated or deleted.
* Corrections are represented as new entries.
* Historical records remain intact.

This invariant enables auditability and replay.

---

### 5.2 Idempotency

All externally triggered effects must be idempotent.

* Replayed messages do not duplicate effects.
* Retry does not create duplicate ledger entries.
* Idempotency keys uniquely identify effects.

Idempotency failures lead to financial corruption.

---

## 6. Asynchrony Invariants

### 6.1 Execution Independence

Execution correctness must not depend on asynchronous systems.

* Message brokers
* Consumers
* Read models
* WebSocket delivery

If asynchronous delivery fails, execution remains correct.

---

### 6.2 Eventual Consistency Boundaries

Only derived state may be eventually consistent.

* Read models may lag.
* Execution state may not.

Derived inconsistency is acceptable. Authoritative inconsistency is not.

---

## 7. Recovery Invariants

### 7.1 Replayability

Derived state must be reconstructible from authoritative records.

* Positions must be rebuildable from execution records.
* Funds availability must be recomputable from ledger entries.
* Settlement state must be auditable.

If replay fails, the system is incorrect.

---

### 7.2 Detectability of Divergence

State divergence must be detectable.

* Reconciliation compares live and rebuilt state.
* Mismatches are surfaced explicitly.
* Silent divergence is forbidden.

Detection is mandatory even if correction is manual.

---

## 8. Security Invariants

### 8.1 Authorization Before Effect

No financial effect may occur without prior authorization.

* Authentication must succeed.
* Authorization must be checked.
* Kill switches must be evaluated.

Authorization failures result in rejection, not partial execution.

---

### 8.2 Least Privilege

Actors may perform only actions explicitly granted.

* Administrative capabilities are restricted.
* Audit and verification endpoints are read-only.
* Privilege escalation paths are prohibited.

---

## 9. Audit Invariants

### 9.1 Complete Audit Coverage

All security-critical and financial actions must be audited.

* Order placement and cancellation
* Execution and settlement
* Capital movement
* Administrative actions
* Kill switch changes

Missing audit records indicate a system failure.

---

### 9.2 Tamper Evidence

Audit records must be tamper-evident.

* Records are append-only.
* Ordering is preserved.
* Integrity is verifiable independently.

Audit integrity must not rely on operational logs.

---

## 10. Operational Invariants

### 10.1 Fail-Closed Behavior

On uncertainty or partial failure, the system must reject actions.

* Capital checks fail closed.
* Execution blocks under kill switches.
* Unknown state results in denial.

Fail-open behavior is not permitted.

---

### 10.2 Controlled Blast Radius

Operational controls must limit damage.

* Kill switches stop propagation.
* Asynchronous failures do not cascade into execution.
* Recovery paths exist.

---

## 11. Invariant Enforcement

Invariants are enforced through:

* Structural boundaries
* Transactional guarantees
* Explicit state machines
* Deterministic replay
* Formal verification
* Operational controls

Testing alone is insufficient.

---

## 12. Summary

These invariants define the correctness contract of the system.

They are non-negotiable. Any optimization, feature addition, or refactor must preserve them. The system is considered incorrect if any invariant can be violated, even under rare concurrency or failure conditions.
