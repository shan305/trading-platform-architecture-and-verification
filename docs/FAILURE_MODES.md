# Failure Modes

## 1. Purpose

This document enumerates known and anticipated failure modes in correctness-critical trading systems and explains how the architecture detects, prevents, or contains them.

Failure modes are treated as first-class design inputs. The absence of an explicit mitigation does not imply safety.

---

## 2. Concurrency and Ordering Failures

### 2.1 Time of Check Time of Use Race

**Description**
Capital is checked outside the execution transaction and consumed later.

**Risk**
Concurrent orders pass checks and over-commit capital.

**Mitigation**
Capital checks and reservations occur inside transactional boundaries using authoritative ledger state.

---

### 2.2 Non-Deterministic Matching

**Description**
Matching depends on iteration order, timing, or thread scheduling.

**Risk**
Replay produces different results than live execution.

**Mitigation**
Single-threaded per book processing and deterministic price-time ordering.

---

### 2.3 Partial Commit on Failure

**Description**
Some execution effects commit while others fail.

**Risk**
Corrupted financial state.

**Mitigation**
All execution effects are applied within a single atomic transaction.

---

## 3. Accounting Failures

### 3.1 Mutable Balance Drift

**Description**
Balances are updated in place without an immutable history.

**Risk**
Silent corruption and inability to audit or replay.

**Mitigation**
Append-only ledger entries with compensating corrections.

---

### 3.2 Duplicate Financial Effects

**Description**
Retries create duplicate ledger entries or fills.

**Risk**
Incorrect balances and positions.

**Mitigation**
Idempotency enforced via correlation identifiers and uniqueness constraints.

---

### 3.3 Stale Reservations

**Description**
Capital reservations are not released after execution or cancellation.

**Risk**
Artificial capital exhaustion.

**Mitigation**
Explicit reservation lifecycle and reconciliation checks.

---

## 4. Asynchronous System Failures

### 4.1 Message Broker Unavailability

**Description**
Event broker is unavailable or drops messages.

**Risk**
Downstream systems miss updates.

**Mitigation**
Transactional outbox with retryable publishing. Execution correctness is unaffected.

---

### 4.2 Consumer Lag or Failure

**Description**
Read model consumers fall behind or crash.

**Risk**
User-facing data becomes stale.

**Mitigation**
Read models are non-authoritative. Lag does not affect execution.

---

### 4.3 Duplicate Event Delivery

**Description**
Events are delivered more than once.

**Risk**
Read model corruption.

**Mitigation**
Consumers are idempotent and version-aware.

---

## 5. Recovery Failures

### 5.1 Incomplete State Reconstruction

**Description**
Derived state cannot be rebuilt from authoritative records.

**Risk**
Hidden data loss or corruption.

**Mitigation**
Deterministic replay and reconciliation checks.

---

### 5.2 Silent Divergence

**Description**
Live derived state diverges from replayed state without detection.

**Risk**
Long-term financial inconsistency.

**Mitigation**
Scheduled reconciliation and explicit divergence alerts.

---

## 6. Security and Authorization Failures

### 6.1 Unauthorized Execution

**Description**
Execution occurs without valid authorization.

**Risk**
Illicit trades or capital movement.

**Mitigation**
Authorization and kill switch checks enforced inside execution path.

---

### 6.2 Privilege Escalation

**Description**
User gains access to administrative actions.

**Risk**
System-wide compromise.

**Mitigation**
Role-based access control and restricted administrative endpoints.

---

## 7. Audit and Observability Failures

### 7.1 Missing Audit Records

**Description**
Security or financial actions are not audited.

**Risk**
Loss of traceability.

**Mitigation**
Mandatory audit writes for all critical actions.

---

### 7.2 Audit Log Tampering

**Description**
Audit records are altered or removed.

**Risk**
Forensic invalidation.

**Mitigation**
Append-only audit logs with cryptographic chaining and integrity verification.

---

## 8. Operational Failures

### 8.1 Runaway Execution

**Description**
Execution continues during an incident.

**Risk**
Escalating damage.

**Mitigation**
Kill switches enforced at order intake and execution.

---

### 8.2 Fail-Open Behavior

**Description**
System proceeds despite uncertainty.

**Risk**
Undefined financial state.

**Mitigation**
Fail-closed behavior across all critical checks.

---

## 9. External Dependency Failures

### 9.1 Market Data Feed Issues

**Description**
Delayed or missing price updates.

**Risk**
Incorrect trigger activation.

**Mitigation**
Explicit trigger logic and conservative activation rules.

---

### 9.2 Clock Skew

**Description**
Inconsistent timestamps across components.

**Risk**
Incorrect ordering or settlement timing.

**Mitigation**
Centralized time source and monotonic ordering guarantees.

---

## 10. Failure Detection and Response

Failure handling follows these principles:

* Detect early
* Reject rather than guess
* Preserve evidence
* Limit blast radius
* Enable replay and investigation

Recovery is prioritized over availability when correctness is at risk.

---

## 11. Summary

Failure modes are inevitable in distributed systems. This architecture acknowledges them explicitly and designs for containment, detection, and recovery rather than assuming ideal conditions.

Correctness is preserved not by the absence of failure, but by the system’s response to it.

