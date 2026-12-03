# Resource Monitoring and Cost Optimization — Detailed Contract

**Status:** Approved design. **Implementation authorization:** None.

## 1. Resource ledger
Track CPU time/percent, RAM and peak working set, GPU/VRAM if available, storage, I/O, network bytes, provider requests, tokens, worker/agent time, energy estimates, external monetary cost and human review attention. Every metric is labeled measured, estimated or unknown with source and timestamp.

## 2. Budgets
Every mission, agent, provider profile, simulation and background service declares resource ceiling, concurrency, duration, cost ceiling and stop conditions. Budgets are inherited only as upper bounds; sub-work packages cannot exceed parent limits. User can inspect and change limits through explicit settings.

## 3. Priority classes
1. Identity, policy, audit, safety and emergency controls.
2. Active voice interaction and runtime health.
3. Approved foreground mission work.
4. User-requested visual workspace.
5. Background indexing, discovery, maintenance and ambient City effects.

Under pressure, pause or throttle lower classes first.

## 4. Optimization methods
Bound context size; cache only authorized and freshness-checked data; deduplicate requests; batch low-priority work; cap parallel agents; schedule heavy work during idle windows; use adaptive rendering; prefer simple local tools; use free tiers only within privacy/quality limits; and expose model/provider routing rationale.

## 5. Cost governance
Separate free quota, usage-based cost, subscription, infrastructure and indirect operational cost. No paid service, API quota purchase or cloud resource is assumed. No silent fallback may incur cost or transfer more data. Warn before reaching user-defined limits.

## 6. Safety
Do not optimize by weakening access control, deleting audit, skipping tests, lowering evidence standards or moving restricted data to a cheaper provider. Emergency stop/cancel remains responsive even under resource exhaustion.

## 7. Acceptance
Resource measurements are attributable; budget enforcement is tested; concurrency is bounded; pressure triggers graceful degradation; cost estimates disclose uncertainty; stop controls work; and no hidden charges/data egress occur.
