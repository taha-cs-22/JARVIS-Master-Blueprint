# JARVIS Intelligence and Model Gateway v1.0

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

The intelligence layer interprets requests, clarifies intent, builds proposals, decomposes missions, and evaluates results. Model gateway routes by capability, risk, language, latency, context, privacy, and cost.

Initial approach: hosted-API-first, free/low-cost preferred, MockProvider for deterministic testing, paid providers optional, local models deferred. Provider responses and tool calls are untrusted proposals. Runtime normalizes tool requests into typed intents and sends them through policy/approval/action gate.

Record model/provider/version, redaction, latency, token/cost use, and errors without exposing secrets. Fallback cannot widen data disclosure.
