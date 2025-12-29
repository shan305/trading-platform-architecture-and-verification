# Benchmarks

## 1. Purpose

This document presents empirical performance measurements for the system under correctness-preserving conditions.

Benchmarks are used to validate that deterministic execution, atomic accounting, and verification guarantees remain intact under load. Performance results are interpreted only in the context of maintained invariants.

---

## 2. Benchmark Philosophy

Performance is measured after correctness is established.

The system is not optimized for maximum raw throughput. It is designed to preserve safety properties under concurrency, retries, and partial failures. Benchmarks therefore emphasize stability, predictability, and absence of correctness regressions.

---

## 3. Test Environment

Benchmarks were executed in a controlled environment.

Characteristics:

* Single write-side execution path
* In-memory matching per instrument
* PostgreSQL as the system of record
* Transactional outbox enabled
* Read models enabled but non-blocking

All benchmarks were executed with correctness checks enabled.

---

## 4. Workloads

### 4.1 Order Submission Load

Simulated workloads include:

* Market orders
* Limit orders
* Concurrent orders targeting shared capital
* Mixed order types

Orders are submitted concurrently to stress transactional boundaries.

---

### 4.2 Execution Contention

Execution contention scenarios include:

* Multiple orders competing for the same capital
* Partial fills across multiple counterparties
* Interleaved execution and cancellation

These scenarios are designed to surface race conditions.

---

### 4.3 Asynchronous Stress

Asynchronous components are intentionally stressed:

* Delayed event publishing
* Duplicate event delivery
* Consumer lag

Execution correctness is observed independently of delivery behavior.

---

## 5. Metrics Collected

The following metrics are collected:

* End to end order latency
* Execution latency
* Commit time variance
* Throughput under contention
* Rejection rates due to capital constraints
* Error and rollback rates

Metrics are correlated with invariant checks.

---

## 6. Observed Results

### 6.1 Latency

Observed latencies remain stable under load.

* Median latency remains low and predictable
* Tail latency increases under contention but remains bounded
* No latency spikes correspond to correctness violations

Latency degradation results in rejection, not corruption.

---

### 6.2 Throughput

Throughput scales linearly until transactional contention becomes the limiting factor.

* Increased concurrency increases contention rather than inconsistency
* Throughput degrades gracefully
* No execution anomalies are observed

The system prioritizes correctness over throughput.

---

### 6.3 Rejection Behavior

Under constrained capital:

* Orders are rejected deterministically
* No partial reservations occur
* No over-commitment is observed

Rejections are explicit and auditable.

---

## 7. Correctness Under Load

During all benchmark runs:

* No invariant violations were observed
* No negative capital states occurred
* No duplicate financial effects were produced
* Replay verification succeeded

Benchmarks confirm that correctness properties hold under stress.

---

## 8. Comparison to Naive Designs

Comparative testing against naive implementations demonstrates:

* Mutable balance designs exhibit over-commitment under concurrency
* Optimistic retry designs produce duplicate effects
* Event-driven execution without transactional boundaries leads to inconsistency

The documented architecture avoids these failure classes.

---

## 9. Limitations

Benchmarks do not attempt to measure:

* Maximum theoretical throughput
* Performance under hardware saturation
* Global distribution latency

Results are intended to validate correctness preservation, not peak capacity.

---

## 10. Reproducibility

Benchmarks are reproducible given:

* Identical execution logic
* Identical database configuration
* Identical workload generation

Results are deterministic for the same inputs.

---

## 11. Summary

Benchmarks demonstrate that the system maintains deterministic execution and capital safety under concurrent load.

Performance degrades predictably when limits are reached. Correctness is preserved at all times. Throughput is constrained deliberately to uphold safety guarantees.

