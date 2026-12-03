# CAP-024 — Universal Context Continuity

**Status:** APPROVED DESIGN. **Implementation authorization:** None. **Primary owner:** Runtime/Experience.

## Purpose
Allow the user to resume an approved conversation, project or mission across trusted devices without losing essential state or leaking unrelated information.

## Context package
Session/task ID; concise summary; current state; approved scope; relevant artifact pointers; provenance; sensitivity; expiry; source device; destination principal/device; schema version. Exclude credentials and ambient memory.

## Interfaces
Consumes runtime session state, device trust, context selection and user handoff request. Produces a minimal signed/validated handoff package and receipt.

## Governance
Device trust is checked before transfer. Destination revalidates identity, policy, scope and approval before any action. Handoff does not transfer approval or broaden memory access. Revocation invalidates pending handoffs.

## Resource model
Package size, synchronization bandwidth, retention and conflict reconciliation. Prefer references to large artifacts where authorized.

## Failures
Untrusted destination → deny; stale context → refresh; conflicting edits → preserve both; expired package → reject; runtime unavailable → read-only recovery where safe.

## Acceptance
Minimal disclosure, integrity, expiry, revocation, conflict handling, no authority transfer and successful resume without duplicate runtime.
