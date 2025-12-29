# Verification

## 1. Purpose

This document describes how system correctness is verified beyond conventional testing.

Verification focuses on proving that core safety properties hold under concurrency, retries, partial failures, and operational stress. The goal is not to demonstrate functional behavior, but to validate that incorrect states are unreachable.

---

## 2. Verification Philosophy

Correctness in trading systems cannot be established through unit or integration tests alone.

This system applies multiple independent verification techniques:

* Deterministic replay of authoritative records
* Adversarial concurrency testing
* Formal specification and model checking
* Empirical validation under load

Each technique covers failure classes that the others cannot.

---

## 3. Deterministic Replay Verification

### 3.1 Objective

Verify that derived state is a pure function of authoritative records.

Derived state includes:

* Positions
* Capital availability
* Settlement outcomes

If replay produces different results than live state, correctness is violated.

---

### 3.2 Replay Process

1. Snapshot current derived state.
2. Remove derived state from the database.
3. Load authoritative records in deterministic order.
4. Reapply records using the same execution logic.
5. Rebuild derived state.
6. Compare rebuilt state to the snapshot.

Any mismatch is treated as a correctness defect.

---

### 3.3 Properties Verified

* Deterministic ordering
* Absence of hidden side effects
* Correct handling of partial fills
* Correct application of fees and reservations

Replay is repeatable and produces identical results for the same input set.

---

## 4. Adversarial Concurrency Testing

### 4.1 Objective

Expose race conditions that do not appear under nominal load.

Concurrency tests intentionally introduce:

* Parallel order placement
* Conflicting capital usage
* Retry amplification
* Artificial delays

The system is tested under conditions designed to break optimistic assumptions.

---

### 4.2 Expected Outcomes

* No over-commitment of capital
* No partial commits
* No duplicate financial effects
* Deterministic outcomes

Failure under adversarial concurrency is treated as a design flaw.

---

## 5. Formal Specification

### 5.1 Scope

Formal verification is applied to the accounting and reservation kernel.

Verified properties include:

* Capital safety
* Atomicity of reservation and execution
* Idempotency of effects
* Absence of time of check time of use races

Non-critical components such as UI, delivery mechanisms, and read models are excluded.

---

### 5.2 Model Characteristics

The formal model:

* Abstracts away implementation details
* Represents state transitions explicitly
* Models concurrency and reordering
* Allows adversarial scheduling

This enables reasoning about worst-case interleavings.

---

### 5.3 Model Checking

Safety invariants are expressed formally and checked exhaustively.

If an invariant can be violated under any interleaving, the model is rejected.

Formal verification provides guarantees that testing cannot.

---

## 6. Empirical Validation

### 6.1 Benchmarking Goals

Benchmarks are used to validate:

* Latency under load
* Throughput with correctness guarantees intact
* Absence of correctness regressions at scale

Performance is measured only after correctness is established.

---

### 6.2 Failure Observation

Benchmarks include intentional stress cases:

* Saturated order submission
* Concurrent conflicting orders
* Event delivery delays

Observed behavior is compared against expected invariants.

---

## 7. Verification of Asynchronous Boundaries

### 7.1 Outbox Validation

Verification confirms that:

* Events are persisted atomically with business state
* Duplicate publishing does not affect correctness
* Event loss does not affect execution

Execution correctness does not depend on consumer behavior.

---

### 7.2 Read Model Verification

Read models are validated by:

* Rebuilding projections from event history
* Comparing projections against authoritative state
* Verifying idempotent handling

Inconsistencies are acceptable only in derived views.

---

## 8. Audit Verification

Audit logs are verified independently.

Verification includes:

* Hash chain recomputation
* Ordering validation
* Detection of deletion or modification

Audit verification does not rely on application trust.

---

## 9. Limits of Verification

Verification does not claim to prove:

* Absence of all bugs
* Correctness of external dependencies
* Business correctness of trading strategies

Verification proves that specified safety properties hold under modeled conditions.

---

## 10. Verification Artifacts

Artifacts include:

* Formal specifications
* Model checking results
* Replay reports
* Concurrency test outcomes
* Benchmark measurements

Artifacts are retained for review and re-execution.

---

## 11. Summary

Correctness is established through layered verification.

Replay proves determinism.
Adversarial testing exposes race conditions.
Formal methods validate safety properties.
Empirical testing confirms behavior under load.

Together, these techniques provide strong assurance that the system behaves correctly even under adverse conditions.

