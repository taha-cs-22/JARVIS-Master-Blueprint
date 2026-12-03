# Model Gateway and Provider Routing

**Status:** APPROVED DESIGN. **Provenance:** Newly authored. **Implementation authorization:** None.

## Provider profile
Provider ID/version, endpoint class, model ID, capabilities, context/output limits, tool support, streaming, structured output, language coverage, region/retention terms, cost profile, health, rate limits, credential reference, and approval state.

## Routing inputs
Task class, sensitivity, required capability, quality threshold, latency budget, context size, cost budget, language, availability, and user preference. Routing is deterministic and explainable where practical.

## Data-egress guard
Classify and minimize content before provider call. Secrets and restricted evidence are denied. Personal/sensitive data require explicit policy and consent. Provider fallback cannot widen data classes or destinations. Record provider/model/version and redaction decisions.

## Tool-call loop
Normalize provider tool calls into typed proposals. The runtime validates schema, tool allowlist, scope, policy, approval, and budget before invocation. Provider response never directly executes tools.

## Resilience
Timeout, bounded retry, rate-limit handling, circuit breaker, cancellation, and safe fallback. Never expose credentials or raw provider errors. Preserve conversation/task state across fallback.
