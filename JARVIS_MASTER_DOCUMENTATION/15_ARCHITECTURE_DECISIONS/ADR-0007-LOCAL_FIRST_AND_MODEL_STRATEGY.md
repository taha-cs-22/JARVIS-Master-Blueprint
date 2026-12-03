# ADR-0007 — Local-First and Cost-Conscious Model Strategy

**Status:** Accepted strategic direction; specific providers remain unselected. **Implementation authorization:** Not granted.

## Context
The user prioritizes privacy and local control while currently preferring a free/low-cost route. Target hardware is constrained and has no NVIDIA GPU; a large always-on local model cannot be assumed feasible.

## Decision
- Prefer local processing/storage when practical and safe.
- Initially evaluate approved low-cost/free hosted model APIs through a provider-neutral Model Gateway.
- Use deterministic mock providers for tests.
- Defer local model runtime until feasibility is benchmarked on actual hardware.
- Do not assume paid subscriptions, paid cloud infrastructure or external accounts.
- No provider/model is permanently selected by this ADR.

## Consequences
Data-class routing, minimization, disclosure, quotas and cost ceilings are mandatory. Provider selection must compare quality, latency, reliability, Egyptian Arabic, privacy/data retention, egress, licensing, Windows compatibility, resource footprint, cost and exit strategy. Silent fallback may not widen data sharing or cost.

## Rejected alternatives
Assuming a large local model is always best; hard-coding one hosted provider; silently routing restricted data to another provider; and adopting paid services without user approval.

## Revisit
Provider choices may be proposed based on benchmark evidence. Adoption, subscription, external account creation, model download or cloud deployment requires separate explicit approval.
