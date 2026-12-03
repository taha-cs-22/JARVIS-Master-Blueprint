# Observability and Operational SLO Framework

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

## Signals
Logs, metrics, traces, events, health checks, resource snapshots, and audit records have distinct purposes. Audit is authoritative for actions; telemetry is operational and may be sampled. Do not mix private conversation content into routine logs.

## Correlation
Propagate trace/correlation IDs across conversation, mission, work package, agent, tool, provider, artifact, and audit events. Record versions and timestamps. Redact secrets and sensitive payloads.

## Health dimensions
Liveness, readiness, dependency health, queue lag, voice latency, provider latency/error, memory availability, storage integrity, scheduler saturation, resource pressure, and audit continuity.

## SLO design
Set targets only after baseline measurement on named hardware and workload. Define availability, latency percentiles, error budget, recovery objectives, and user-experience priority. Do not claim targets without measured evidence.

## Alerting
Prioritize actionable alerts, deduplicate, apply attention budgets, and document runbooks. Critical authorization/audit failures are surfaced as degraded/blocked, not silently bypassed.

## Acceptance
Trace continuity, redaction tests, health accuracy, alert noise, disk-pressure behavior, and measurable SLO baseline.
