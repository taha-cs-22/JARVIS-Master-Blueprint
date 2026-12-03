# ADR-0013 — One Operational Reality, Multiple Views

**Status:** Accepted design invariant. **Implementation authorization:** None.  
**Historical source:** JARVIS-ADR-018.

## Decision
City, dashboards, projects, agent profiles, reports and visual workspaces reference shared authoritative entities and read models. Domain services own state; UI surfaces project that state with provenance and freshness.

## Consequences
Stable entity IDs, explicit state ownership, versioned read models, event reconciliation and access-filtered projections are required. Views may cache only with freshness/source metadata. Edits go to owning services; no shadow mission/project database.

## Failure behavior
Stale projection is labeled stale. Missing source is marked unavailable. Conflicting versions are surfaced and reconciled, never silently overwritten.

## Acceptance
Cross-view consistency, traceability to owning services, stale-data disclosure and no duplicate authoritative state.
