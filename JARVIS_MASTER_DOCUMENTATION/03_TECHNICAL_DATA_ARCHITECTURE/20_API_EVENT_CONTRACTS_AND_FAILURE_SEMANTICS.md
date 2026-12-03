# API, Event Contracts and Failure Semantics

**Status:** APPROVED DESIGN baseline. **Implementation authorization:** None.

## 1. Contract principles
Every boundary has an owner, version, authenticated principal, authorization scope, request/response schema, idempotency rule, timeout, cancellation semantics, retry policy, error taxonomy, correlation ID, audit event, and compatibility policy. Internal IPC is still a trust boundary. No caller is trusted because it is local.

## 2. API classes
- **Query:** read-only, scoped, consistent read model.
- **Command:** requests a state transition; requires policy evaluation and may require approval.
- **Stream:** events or progress; must support reconnect cursor and bounded buffering.
- **Artifact transfer:** content-addressed manifest and explicit destination/sensitivity.
- **Administrative:** highly restricted, human-controlled, never exposed to ordinary agents.

## 3. Event envelope
Required: event_id, event_type, schema_version, occurred_at, recorded_at, producer_id, principal_id, scope_id, correlation_id, causation_id, sensitivity, payload, provenance_ref. Event consumers must be idempotent. Ordering is guaranteed only within a declared partition/aggregate sequence. Replay must not repeat external side effects.

## 4. Error taxonomy
- INVALID_ARGUMENT: caller input/schema invalid.
- UNAUTHENTICATED / UNAUTHORIZED: identity or scope missing/denied.
- APPROVAL_REQUIRED / APPROVAL_EXPIRED: human gate absent or stale.
- POLICY_DENIED: explicit policy prohibition.
- RESOURCE_EXHAUSTED: budget/quota/queue limit.
- CONFLICT / VERSION_MISMATCH: optimistic concurrency failed.
- NOT_FOUND: resource absent or intentionally concealed.
- DEPENDENCY_UNAVAILABLE: downstream unavailable.
- DEADLINE_EXCEEDED / CANCELLED: bounded interruption.
- DATA_INTEGRITY_ERROR: hash/sequence/provenance failure.
- INTERNAL: opaque correlation ID; no secret-bearing stack trace to user.

## 5. Failure behavior
Fail closed for authorization, approval, audit, identity, scope, and data-classification failures. Fail soft only for optional presentation/telemetry features. Retries are bounded, jittered, idempotent, and never applied blindly to non-idempotent external actions. A timeout does not prove that a remote action did not happen; query/reconcile before retry.

## 6. Compatibility
Minor additive schema changes require tolerant readers only where safe. Breaking changes require major version, migration, dual-read/dual-write plan where appropriate, rollback, and compatibility tests. Security-sensitive command schemas reject unknown fields.

## 7. Acceptance
Contract tests cover valid/invalid payloads, unauthorized principal, expired approval, duplicate event, out-of-order event, timeout, cancellation, partial stream reconnect, downstream outage, replay, version mismatch, and audit unavailability.
