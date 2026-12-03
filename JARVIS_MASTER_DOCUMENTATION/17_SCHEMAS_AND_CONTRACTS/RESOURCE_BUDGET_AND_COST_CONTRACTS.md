# Resource Budget and Cost Contracts

**Status:** APPROVED DESIGN — conceptual contract. **Implementation authorization:** None.

Budget envelope: ID; mission/work package; CPU time; RAM ceiling; disk ceiling; network bytes/requests; token ceiling; API monetary ceiling; worker time; concurrency; deadline; reserve; stop threshold; approver; validity.

Track estimated, reserved, actual, and remaining separately. Every measurement has unit, timestamp, source, and confidence. Cost ceilings state currency and billing period. Unknown is not zero.

Scheduler reserves before dispatch, checks at checkpoints, and stops new work at the ceiling. Running tasks receive cooperative cancellation; non-cancellable work is reported. No silent provider switch that increases cost or data disclosure.

Acceptance: budget exhaustion, inaccurate estimates, provider rate limits, low RAM/disk, cancellation latency, and accounting reconciliation.
