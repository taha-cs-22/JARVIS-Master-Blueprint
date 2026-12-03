# CAP-025 — Capability Lifecycle and Compatibility

**Status:** APPROVED DESIGN. **Implementation authorization:** None. **Primary owner:** Civilization/Governance.

## Purpose
Register capabilities, versions, dependencies, contracts, health, support windows, deprecation and migration across the JARVIS civilization.

## Interfaces
Consumes capability descriptors, schema/API versions, dependency metadata, security attestations and acceptance evidence. Produces compatibility decisions, lifecycle proposals, migration plans and deprecation notices.

## Lifecycle
Proposed → Designed → Reviewed → Approved → Constructing → Active → Degraded/Paused → Retiring → Archived. Activation requires human approval and all mandatory gates.

## Governance
A capability cannot self-register as Active, widen its permissions, change its trust zone, or modify policy. Semantic versioning does not replace security review. Breaking changes require migration and rollback.

## Resource model
Dependency count, maintenance burden, storage, runtime footprint and upgrade cost. Avoid unnecessary components.

## Failures
Unknown dependency → block activation; incompatible schema → migration required; unsupported version → restrict; failed migration → rollback and preserve data.

## Acceptance
Unique stable IDs, compatibility matrix, dependency cycle detection, migration tests, deprecation window, rollback and audit.
