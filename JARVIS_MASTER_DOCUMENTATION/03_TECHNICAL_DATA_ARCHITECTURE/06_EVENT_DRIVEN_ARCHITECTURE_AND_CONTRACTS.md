# Event-Driven Architecture & Message Contracts

**Document ID:** JVC-TA-006  
**Status:** Design specification

## 1. Purpose

Define how services communicate material state changes without tight synchronous coupling. Events provide a durable history of what happened; they do not replace authoritative aggregate state or policy decisions.

## 2. Event envelope

Every event SHOULD include:
- `event_id` — globally unique;
- `event_type` and `schema_version`;
- `occurred_at` and `recorded_at`;
- `producer_service`;
- `aggregate_type`, `aggregate_id`, `aggregate_revision`;
- `correlation_id`, `causation_id`, `trace_id`;
- `principal_id` and agent identity where applicable;
- `classification`;
- `payload`;
- `provenance_refs`;
- optional idempotency/deduplication key.

Avoid embedding secrets or large file contents in events. Use access-controlled artifact references.

## 3. Event versus command

A command requests a change: `mission.start.requested`. An event states that a fact occurred: `mission.started`. Commands may be rejected; events are published only after the owning service accepts and commits the transition.

A message must not be named as a completed event before the operation has actually completed.

## 4. Delivery semantics

Assume at-least-once delivery unless a proven transport guarantees otherwise. Consumers must be idempotent. Exactly-once end-to-end behavior is not assumed. Use:
- transactional outbox or equivalent durable publication;
- consumer inbox/deduplication;
- aggregate revision checks;
- retry with bounded backoff;
- dead-letter/quarantine handling;
- replay and reconciliation tools.

## 5. Ordering

Ordering is guaranteed only within a declared aggregate stream or partition. Consumers must not assume global total ordering. Use aggregate revision/sequence for conflict resolution. Wall-clock timestamps are not a sufficient ordering key.

## 6. Event categories

- Identity and session events.
- Policy and approval events.
- Mission/task/workflow events.
- Agent and tool invocation events.
- Knowledge and memory events.
- Civilization and construction events.
- Resource and health events.
- Presentation and notification events.
- Delivery and evaluation events.

## 7. Example mission lifecycle events

`mission.created`, `mission.plan.proposed`, `mission.approval.requested`, `mission.approval.granted`, `mission.execution.started`, `task.started`, `task.progressed`, `task.completed`, `task.failed`, `mission.verification.completed`, `delivery.prepared`, `delivery.acknowledged`, `mission.evaluated`, `mission.closed`.

The event sequence is illustrative; actual events must correspond to committed transitions and policy requirements.

## 8. Failure handling

- If publication fails after state commit, outbox recovery republishes.
- If a consumer fails, retry within limits then quarantine with diagnostics.
- If duplicate event arrives, consumer detects prior processing.
- If event schema is unsupported, quarantine; do not silently discard.
- If a consumer projection is corrupt, rebuild from authoritative state/events.
- If the event transport is unavailable, critical commands may be rejected or persisted locally according to a documented offline policy; never claim that a remote subscriber received the event.

## 9. Event retention and privacy

Event payloads should be minimal. Detailed sensitive data belongs in protected domain storage. Audit records may have stricter retention than operational events. Retention, compaction and replay access require explicit policy.

## 10. Observability

Every event flow carries correlation and trace IDs. Metrics include publication delay, consumer lag, retry count, quarantine count, duplicate count and replay duration. Payload content must not be indiscriminately logged.

## 11. Acceptance criteria

- Duplicate delivery does not duplicate side effects.
- Committed state changes can be republished after a crash.
- Consumers reject unsupported schemas visibly.
- Aggregate ordering is deterministic.
- Event replay can rebuild projections without re-running external side effects.
