# Resource Monitoring and Cost Optimization

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

## Resource dimensions
CPU, RAM, GPU/VRAM if available, disk, network bytes/requests, provider latency/quotas, tokens, agent time, energy, external monetary cost, and human attention.

## Attribution
Where feasible attribute usage to process, service, mission, work package, agent, provider, model, visual workspace, and storage class. Measurements include unit, timestamp, source, confidence, and environment.

## Budget hierarchy
Global safety reserve → runtime/voice reserve → active approved mission → worker allocation → background discovery/indexing/simulation → decorative rendering. User may set explicit caps; agents cannot increase them.

## Optimization
Batch requests where safe; cache non-sensitive derived results; limit concurrency; choose fit-for-purpose model; reduce redundant retrieval; pause low-priority background tasks; use progressive visual loading; expire caches according to policy.

## Cost integrity
Separate estimates, reservations, actual usage, and remaining. Include currency/billing period. Unknown usage is not zero. No silent provider switch or paid usage above the approval ceiling.

## Acceptance
Budget overrun, provider rate limits, low RAM/disk, inaccurate estimate, cancellation, cost reconciliation, and resource attribution tests.
