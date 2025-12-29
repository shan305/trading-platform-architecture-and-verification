# Threat Model

## 1. Purpose

This document identifies security and correctness threats relevant to the trading backend and describes architectural mitigations.

The objective is to reason explicitly about risk rather than assume ideal operating conditions. Threats are evaluated in the context of correctness-critical financial systems.

---

## 2. Assets

The following assets are considered critical:

* Capital integrity
* Order and execution integrity
* Funds and reservation records
* Audit log integrity
* Authorization boundaries
* Deterministic execution behavior

Loss or corruption of any asset constitutes a system failure.

---

## 3. Adversaries

### 3.1 External Attacker

Capabilities:

* Network access to public APIs
* Ability to submit malformed or malicious requests
* Ability to replay or flood requests

Objectives include unauthorized execution, denial of service, or data exfiltration.

---

### 3.2 Malicious or Compromised User

Capabilities:

* Valid authentication credentials
* Legitimate access to some system functions

Objectives include privilege escalation, capital abuse, or manipulation of execution behavior.

---

### 3.3 Compromised Administrative Credential

Capabilities:

* Administrative API access
* Ability to modify operational controls

Objectives include suppressing audit evidence or enabling unauthorized execution.

---

### 3.4 Infrastructure Failure or Fault

Capabilities:

* Partial outages
* Delayed or duplicated messages
* Clock skew or storage errors

These are treated as adversarial conditions rather than benign failures.

---

## 4. Threat Categories

### 4.1 Authorization Bypass

**Threat**
Execution occurs without valid authorization.

**Impact**
Unauthorized trades or capital movement.

**Mitigations**

* Authentication enforced at trust boundary
* Authorization checks required before execution
* Kill switches enforced inside execution path
* Audit records generated for all privileged actions

---

### 4.2 Capital Over-Commitment

**Threat**
Concurrent orders bypass capital checks.

**Impact**
Negative balances or hidden leverage.

**Mitigations**

* Capital checks inside transactional boundaries
* Append-only reservation ledger
* Atomic execution and reservation updates
* Deterministic rejection under contention

---

### 4.3 Replay and Duplicate Effects

**Threat**
Retries or duplicate messages create multiple financial effects.

**Impact**
Incorrect balances or positions.

**Mitigations**

* Idempotent execution semantics
* Unique correlation identifiers
* Idempotent event consumers

---

### 4.4 State Tampering

**Threat**
Modification or deletion of historical records.

**Impact**
Loss of forensic integrity and audit trust.

**Mitigations**

* Append-only financial records
* Tamper-evident audit logging
* Independent integrity verification

---

### 4.5 Partial Failure Propagation

**Threat**
Failure in one subsystem corrupts others.

**Impact**
System-wide inconsistency.

**Mitigations**

* Strict transactional boundaries
* Asynchronous decoupling via outbox
* Fail-closed behavior on uncertainty

---

### 4.6 Event Delivery Attacks

**Threat**
Dropped, delayed, or duplicated events.

**Impact**
Stale or inconsistent read models.

**Mitigations**

* Execution correctness independent of delivery
* Idempotent consumers
* Replayable projections

---

### 4.7 Audit Suppression

**Threat**
Actions occur without audit records.

**Impact**
Loss of traceability and accountability.

**Mitigations**

* Mandatory audit writes for critical actions
* Audit generation inside execution transaction
* Integrity verification endpoints

---

### 4.8 Denial of Service

**Threat**
Flooding of APIs or execution paths.

**Impact**
Service degradation or unavailability.

**Mitigations**

* Rate limiting before authentication
* Early rejection of abusive requests
* Kill switches to halt execution

---

### 4.9 Insider Misuse

**Threat**
Authorized actors abuse legitimate privileges.

**Impact**
Policy violation or data manipulation.

**Mitigations**

* Least privilege enforcement
* Read-only administrative interfaces for audit
* Full audit coverage of administrative actions

---

## 5. Residual Risks

Some risks remain by design:

* Compromise of the underlying database or host
* Compromise of cryptographic secrets
* Coordinated infrastructure failure beyond modeled conditions

These risks are addressed through operational and organizational controls outside system architecture.

---

## 6. Assumptions

This threat model assumes:

* Cryptographic primitives behave as expected
* Underlying database provides transactional guarantees
* Infrastructure-level security controls are in place

Violations of these assumptions require separate mitigation.

---

## 7. Review and Evolution

The threat model must be revisited when:

* New execution paths are introduced
* Authorization models change
* External integrations are added
* Threat landscape evolves

Threat modeling is an ongoing process.

---

## 8. Summary

This threat model treats failures and adversaries as expected conditions.

By enforcing explicit authority boundaries, atomic execution, immutable records, and independent verification, the system reduces the likelihood and impact of high-risk failure scenarios. Correctness and security are addressed together rather than as separate concerns.

