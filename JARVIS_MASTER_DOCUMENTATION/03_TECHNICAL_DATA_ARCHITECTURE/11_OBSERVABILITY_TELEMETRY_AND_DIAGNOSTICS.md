# Observability, Telemetry & Diagnostics

**Document ID:** JVC-TA-011  
**Status:** Design specification

## 1. Purpose

Make JARVIS understandable and operable without exposing secrets or collecting unnecessary personal data. Observability is an operational support system, not a parallel authority.

## 2. Signals

- **Logs:** discrete events with severity, timestamp, service, correlation and structured fields.
- **Metrics:** numeric measurements over time, including latency, queue depth, resource usage and error rates.
- **Traces:** end-to-end spans across runtime, model, tool, worker and external calls.
- **Health:** liveness, readiness, degraded capabilities and dependency state.
- **Audit:** attributable records of authorization and consequential actions; separate from ordinary telemetry.

## 3. Correlation model

Use trace ID, correlation ID, request ID, session ID, mission ID, task ID, agent ID, tool invocation ID and approval ID as applicable. Never rely on free-text search alone to reconstruct a consequential action.

## 4. Privacy-aware logging

- Never log passwords, API keys, access tokens, private keys or recovery codes.
- Avoid raw audio/transcripts unless explicitly required and permitted.
- Prefer IDs, classifications and hashes to raw sensitive payloads.
- Redact user content by default in diagnostic logs.
- Separate user-visible diagnostics from protected developer diagnostics.
- Apply retention and access control to logs and crash dumps.

## 5. Core metrics

Runtime: startup duration, uptime, crash count, readiness, restart attempts.  
Voice: wake false accepts/rejects, STT/TTS latency, interruption latency.  
Model: provider latency, token use, error rate, fallback count and cost.  
Agents: queue depth, execution duration, cancellation, retries and budget use.  
Tools: invocation count, denial count, error categories and side-effect reconciliation.  
Storage: free space, database latency, index lag and backup status.  
UI/renderer: frame time, memory use, dropped frames and reconnect success.

## 6. Alerting

Alerts are classified by severity, urgency, affected capability, confidence and user impact. Deduplicate repeated symptoms. Avoid notification fatigue. Security alerts must not be silently suppressed by attention management; quiet-hour behavior and emergency override classes require explicit policy.

## 7. Diagnostics bundle

A support bundle should contain version/build identity, sanitized configuration, health snapshot, selected logs, trace references, environment summary, test commands/results and known limitations. It must exclude secrets and sensitive personal data by default. User review is required before external sharing.

## 8. Failure behavior

If telemetry is unavailable, core operations may continue only where required audit is still available. If audit is unavailable, consequential operations are blocked. Missing metrics must be reported as unknown, not zero.

## 9. Acceptance criteria

- A mission can be traced across services by correlation ID.
- Sensitive values are redacted.
- Health distinguishes process liveness from readiness.
- Audit records are protected separately from ordinary logs.
- Diagnostic bundles are reviewable and privacy-safe.
