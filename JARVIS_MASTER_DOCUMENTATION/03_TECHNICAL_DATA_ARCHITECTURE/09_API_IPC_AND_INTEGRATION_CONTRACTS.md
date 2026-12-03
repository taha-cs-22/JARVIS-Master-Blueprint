# API, IPC & Integration Contracts

**Document ID:** JVC-TA-009  
**Status:** Design specification

## 1. Purpose

Define a stable interaction surface for the desktop, voice host, runtime, workers and external systems. Exact protocol selection is deferred until security, maintainability and performance tests are complete.

## 2. Interface classes

- Local application API: desktop and voice client to runtime.
- Internal service API: domain service to domain service.
- Worker invocation API: scheduler to isolated worker.
- Event interface: asynchronous state changes.
- External connector API: third-party systems and cloud services.
- File/artifact interface: controlled access to user-approved files and generated outputs.

## 3. Contract requirements

Every API must specify:
- operation name and semantic purpose;
- caller principal and required capabilities;
- request/response schema and version;
- validation rules and maximum sizes;
- deadline and cancellation semantics;
- idempotency behavior;
- error codes and retryability;
- data classification;
- audit requirements;
- correlation and trace identifiers.

## 4. Command/query separation

Queries must not mutate state. Commands must express intended transitions and include idempotency keys where repeat submission could cause duplicate effects. Long-running operations return an operation ID and status resource.

## 5. Standard response shape

A response SHOULD contain:
`request_id`, `status`, `result` or `operation_ref`, `entity_ref`, `entity_revision`, `error`, `correlation_id`, `server_time`, `schema_version`.

Errors use stable machine-readable codes and safe human-readable explanations. Stack traces and secrets are restricted to protected diagnostics.

## 6. External integration adapter

Each connector declares:
- provider identity and version;
- supported operations;
- scopes/permissions requested;
- authentication method and secret reference;
- data read/write classification;
- rate limits and quotas;
- timeout/retry policy;
- webhook/event verification;
- pagination and incremental sync behavior;
- idempotency and reconciliation;
- data deletion and disconnect behavior.

A connector may read without being allowed to write. Capabilities are operation-specific, not all-or-nothing.

## 7. File access

File operations require explicit roots, allowed extensions/operations where appropriate, size limits and path normalization. Prevent traversal, symlink escapes and unintended access to protected directories. File reads, writes, moves and deletes are separate capabilities. Destructive operations require stronger approval and backup policy.

## 8. Authentication and local trust

Localhost is not a trust boundary by itself. Authenticate IPC clients and bind tokens to principal, audience, expiry and scope. Do not put long-lived secrets in command-line arguments, logs or UI state. Prefer OS-protected secret storage after platform feasibility review.

## 9. API evolution

Use explicit schema versions. Additive changes are preferred; breaking changes require a new major version, consumer inventory, migration plan and compatibility tests. Unknown critical fields or unsupported major versions must fail safely.

## 10. Integration lifecycle

`Proposed → Reviewed → Configured → Authorized → Connected → Healthy/Degraded → Suspended/Revoked → Disconnected`

Connection does not imply permission for every operation. Revocation must invalidate active credentials and prevent new calls. In-flight calls must be reconciled.

## 11. Acceptance criteria

- Desktop cannot call privileged tools directly.
- Every connector operation has a capability and audit mapping.
- API retries do not duplicate non-idempotent side effects.
- Revoked credentials are no longer accepted.
- File path validation prevents escape from approved roots.
- Long-running requests can be queried and cancelled safely.
