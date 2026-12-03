# Model Gateway and Inference Strategy

**Status:** APPROVED DESIGN; provider choices remain conditional  
**Provenance:** Newly authored synthesis of current model strategy.  
**Implementation authorization:** None.

## Gateway responsibility
The Model Gateway abstracts inference providers from agent logic. It owns provider capability discovery, routing, retries, timeouts, streaming, tool-call normalization, token/cost accounting, redaction hooks, model profiles, and safe error handling.

## Strategy
- Initial strategy is hosted-API-first, prioritizing free/low-cost options where quality and reliability are sufficient.
- Mock providers remain available for deterministic tests.
- Paid providers are optional and require explicit configuration/approval.
- Local model runtimes and large model downloads are deferred until the initial product is stable and hardware feasibility is measured.
- No provider is selected merely because it is mentioned in a design document.

## Routing
Route by capability and task risk: tool calling, structured output, coding, reasoning, multilingual voice, latency, context size, privacy, and cost. Fallbacks must preserve task state and not widen data disclosure. If a provider cannot meet privacy or safety requirements, deny or request user direction rather than silently rerouting sensitive content.

## Data protection
Classify inputs before transmission. Redact secrets and unnecessary personal data. Provider disclosure, retention, region, and terms must be reviewed. Credentials are stored outside source/docs and never included in URLs, prompts, logs, or error messages.

## Evaluation
Use task-specific benchmarks, negative controls, tool-loop tests, safety/denial tests, latency and cost measurements, Arabic/Egyptian dialect evaluation, and reproducible model/version records. A model score does not replace policy enforcement.
