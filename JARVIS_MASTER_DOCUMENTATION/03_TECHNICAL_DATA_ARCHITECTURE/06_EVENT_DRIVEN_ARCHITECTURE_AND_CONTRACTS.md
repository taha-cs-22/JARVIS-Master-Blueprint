# Event-Driven Architecture and Contracts

**Status:** APPROVED DESIGN. **Provenance:** Newly authored. **Implementation authorization:** None.

## Event envelope
event_id, event_type, schema_version, occurred_at, recorded_at, actor_id, tenant/user scope, correlation_id, causation_id, aggregate_type/id/version, sensitivity, payload, provenance, integrity metadata.

## Delivery
At-least-once delivery is assumed unless a transport proves otherwise. Consumers must be idempotent. Use durable outbox/inbox patterns for critical state changes. Ordering is guaranteed only per aggregate where required. Events are notifications, not authorization tokens.

## Event families
Conversation/session; mission/work package; agent/tool execution; approval/policy; evidence/audit; memory/knowledge; resource/health; device/presence; lifecycle/version; recovery/incident.

## Security
Validate producer identity, schema, size, scope, replay window, and signature/integrity as appropriate. Redact sensitive payloads. Do not put secrets in event bodies. Consumers independently enforce authorization before action.

## Failure
Retry transient failures with bounded backoff; dead-letter poison events; expose lag and replay controls; preserve causal identifiers. Replaying an event must not repeat external side effects.
