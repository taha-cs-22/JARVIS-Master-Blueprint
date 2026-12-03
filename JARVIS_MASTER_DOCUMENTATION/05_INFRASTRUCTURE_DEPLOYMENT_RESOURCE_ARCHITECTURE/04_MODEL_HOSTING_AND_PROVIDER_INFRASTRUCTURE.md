# Model Hosting and Provider Infrastructure

**Status:** APPROVED DESIGN; providers not selected here. **Implementation authorization:** None.

Initial inference is hosted-API-first with free/low-cost options preferred, MockProvider for deterministic testing, paid providers optional and explicitly configured. Local model runtime/downloads are deferred until initial release stability and hardware feasibility are demonstrated.

Provider infrastructure contract includes endpoint, model/version, capability profile, auth handle, rate limits, region/retention, cost, health, terms, data classes allowed, and revocation. No credentials in source or URLs. Provider selection requires quality, latency, cost, privacy, and resilience benchmarks.
