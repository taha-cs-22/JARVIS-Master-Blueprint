# API, IPC and Error Contracts

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

## API principles
Versioned typed contracts; authenticated local IPC; explicit request IDs; correlation and causation IDs; idempotency for writes; bounded payloads; deadlines; cancellation; stable error codes; and documented compatibility.

## IPC security
Bind only to the required local interface or named pipe. Authenticate the client process/principal. Enforce authorization per operation, not merely at connection time. Reject untrusted remote access by default. Validate message size and schema. Avoid exposing secrets in diagnostics.

## Error envelope
Code; category; safe message; retryable flag; retry-after; correlation ID; component; timestamp; details redacted by classification; recovery hint. Internal stack traces remain in protected diagnostics.

## Error categories
Validation; authentication; authorization; approval-required; scope-denied; resource-exhausted; timeout; cancelled; dependency-unavailable; conflict; stale-version; integrity-failure; provider-error; data-unavailable; internal-fault.

## Retry
Retry only transient and idempotent operations within a bounded budget. Never retry denied actions or stale approvals. Non-idempotent external operations require idempotency keys or human reconciliation.

## Acceptance
Schema compatibility, malformed payload, unauthenticated IPC, replay, duplicate request, oversized message, cancellation, timeout, and secret leakage tests.
