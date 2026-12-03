# API, IPC and Integration Contracts

**Status:** APPROVED DESIGN. **Provenance:** Newly authored. **Implementation authorization:** None.

## Local interfaces
Prefer authenticated local IPC (named pipe or loopback endpoint) with per-user ACL. No unauthenticated LAN binding. UI clients authenticate, negotiate protocol/schema versions, and receive scoped session capabilities.

## API design
Commands express intent and are validated by the owning service. Queries are read-only and access-filtered. Events report state transitions. Use typed schemas, explicit error codes, idempotency keys for mutations, optimistic concurrency tokens, pagination, and bounded payloads.

## Integration adapter
Each external integration declares identity, capabilities, scopes, data classes, endpoint, credential reference, rate limits, retry semantics, version, license/terms, and revocation procedure. External responses are untrusted.

## Compatibility
Version contracts independently from UI releases. Support a documented compatibility window and explicit deprecation. Unknown fields may be ignored only where safe; unknown commands fail closed. Breaking changes require migration and rollback plans.
