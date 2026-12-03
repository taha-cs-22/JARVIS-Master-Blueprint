# Observability, Telemetry and Diagnostics

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

## Signals
Structured logs, metrics, traces, audit events, health/readiness, resource pressure, queue lag, provider latency, agent outcomes, task state, and recovery events. Distinguish operational telemetry from security audit.

## Privacy
No secrets, raw credentials, full sensitive prompts, private user content, or unredacted personal data in ordinary logs. Use correlation IDs, redaction, retention, access control, and export review.

## Health model
Healthy, degraded, unavailable, disabled, not configured, and unknown. A component is healthy only when its actual dependency checks pass. UI must not infer readiness from process existence alone.

## Diagnostics bundle
Explicitly user-initiated, previewable, redacted, bounded in size, and includes only necessary versions/configuration summaries/error codes. Never include memory contents, API keys, private documents, or host incident evidence by default.

## SLOs
Define startup, command response, voice latency, task completion, event lag, recovery time, and resource ceilings after baseline measurement. Do not invent numerical targets before profiling.
