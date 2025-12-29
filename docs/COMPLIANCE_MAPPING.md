# Compliance Mapping

## 1. Purpose

This document maps implemented security and audit controls to relevant control objectives from SOC 2 and ISO IEC 27001.

This mapping is provided for architecture and design review. It does not represent a certification claim or formal compliance attestation.

---

## 2. Scope

The mapping covers controls related to:

* Authentication and authorization
* Abuse prevention
* Audit logging and integrity
* Operational controls
* Monitoring and investigation

Controls outside the backend system scope are excluded.

---

## 3. SOC 2 Trust Services Criteria Mapping

### 3.1 Security Controls

| SOC 2 Control | Control Objective                             | Implemented Mechanism                            |
| ------------- | --------------------------------------------- | ------------------------------------------------ |
| CC6.1         | Logical access restricted to authorized users | Token-based authentication and authorization     |
| CC6.2         | Authentication mechanisms protect access      | Cryptographic password hashing and signed tokens |
| CC6.3         | Access revoked when credentials expire        | Token expiration enforcement                     |
| CC6.6         | Privileged access restricted                  | Role-based access control                        |
| CC6.7         | Least privilege enforced                      | Explicit role separation                         |
| CC7.1         | Protection against abuse                      | Rate limiting and early request rejection        |
| CC7.2         | Logging of security events                    | Dedicated audit subsystem                        |
| CC7.3         | Investigation capability                      | Correlation identifiers and audit querying       |
| CC7.4         | Detection of anomalies                        | Audit integrity verification                     |
| CC8.1         | Change accountability                         | Immutable audit records                          |
| CC8.2         | Secure retention and disposal                 | Controlled archival of audit data                |

---

### 3.2 Availability Controls

| SOC 2 Control | Control Objective         | Implemented Mechanism                   |
| ------------- | ------------------------- | --------------------------------------- |
| CC4.1         | Availability monitoring   | Metrics and structured logging          |
| CC4.2         | Incident response support | Kill switches and audit evidence        |
| CC4.3         | Recovery capability       | Deterministic replay and reconciliation |

---

## 4. ISO IEC 27001 Mapping

### 4.1 Organizational and Identity Controls

| ISO Control | Control Objective          | Implemented Mechanism          |
| ----------- | -------------------------- | ------------------------------ |
| A.5.15      | Access control policy      | Role-based authorization       |
| A.5.16      | Identity management        | Centralized authentication     |
| A.5.17      | Authentication information | Secure credential handling     |
| A.5.18      | Access rights management   | Role enforcement at boundaries |

---

### 4.2 Technical Security Controls

| ISO Control | Control Objective     | Implemented Mechanism               |
| ----------- | --------------------- | ----------------------------------- |
| A.8.15      | Logging               | Dedicated audit logging             |
| A.8.16      | Monitoring activities | Audit querying and verification     |
| A.8.17      | Time synchronization  | Consistent timestamping             |
| A.8.20      | Network security      | Rate limiting and request filtering |
| A.8.23      | Web filtering         | Pre-auth request validation         |

---

### 4.3 Information Protection and Retention

| ISO Control | Control Objective        | Implemented Mechanism     |
| ----------- | ------------------------ | ------------------------- |
| A.5.33      | Protection of records    | Append-only audit records |
| A.5.34      | Protection of logs       | Tamper-evident hashing    |
| A.5.35      | Independent verification | Audit chain verification  |
| A.8.10      | Information deletion     | Controlled archival       |
| A.8.24      | Backup and recovery      | Archive-ready audit data  |

---

## 5. Evidence Types

The following evidence supports the mapped controls:

* Architecture documentation
* Audit log schema and integrity design
* Verification procedures
* Reconciliation and replay reports
* Administrative access restrictions

Evidence is maintained separately from this repository.

---

## 6. Control Gaps and Boundaries

This mapping intentionally excludes:

* Organizational governance processes
* Human resource controls
* Vendor risk management
* Physical security

These controls are outside the technical system boundary.

---

## 7. Use of This Mapping

This document is intended to support:

* Internal architecture review
* Security design assessment
* Compliance planning discussions
* Due diligence conversations

It should not be used as a substitute for formal audits.

---

## 8. Summary

The system implements security and audit controls aligned with common SOC 2 and ISO IEC 27001 objectives.

Controls are enforced structurally within the execution path and supported by verifiable audit evidence. Compliance readiness is achieved through design rather than after-the-fact controls.

