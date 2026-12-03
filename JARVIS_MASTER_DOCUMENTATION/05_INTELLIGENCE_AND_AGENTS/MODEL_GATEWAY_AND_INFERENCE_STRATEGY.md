# Model Gateway and Inference Strategy

**Status:** APPROVED DESIGN; provider choices conditional. **Implementation authorization:** None.

Gateway abstracts inference providers from agent logic: capability discovery, routing, streaming, tool-call normalization, retries/timeouts, model profiles, token/cost accounting, redaction hooks, safe errors.

Initial strategy: hosted-API-first, prefer free/low-cost where quality/reliability suffice; MockProvider for deterministic tests; paid providers optional and explicitly configured; local runtimes/downloads deferred until release stability and hardware feasibility are measured.

Route by capability, risk, tool calling, structured output, coding/reasoning, multilingual voice, latency, context, privacy, and cost. Fallbacks cannot widen data disclosure. Classify/redact before transmission; review provider retention/region/terms. Credentials never appear in URLs, prompts, logs, or errors. Evaluate task benchmarks, tool loops, safety/denial, latency/cost, Arabic quality, reproducible model/version records.
