# Capability, Version and Compatibility Contracts

**Status:** APPROVED DESIGN — conceptual contract. **Implementation authorization:** None.

Capability descriptor: stable ID; semantic version; owner; purpose; public interfaces; input/output schemas; events; dependencies; permissions; data classes; resource envelope; platform support; license; security review; acceptance suite; lifecycle state; deprecation date; migration and rollback instructions.

Compatibility is declared across runtime, API, schema, provider capability, and platform versions. Breaking changes require a major version or explicit migration boundary. Schema migrations are versioned, tested, reversible where possible, and never silently applied to authoritative user data.

A capability is not Available until contract, security, privacy, accessibility, resource, and quality gates pass. Updates are proposals; automatic dependency updates cannot change execution behavior or permissions.

Acceptance: compatibility matrix, consumer contract tests, migration rehearsal, rollback, and lifecycle audit.
