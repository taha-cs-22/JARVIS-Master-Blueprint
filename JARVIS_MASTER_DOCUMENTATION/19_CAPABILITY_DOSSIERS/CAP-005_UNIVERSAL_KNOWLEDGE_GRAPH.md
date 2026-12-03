# CAP-005 — Universal Knowledge Graph

**Status:** APPROVED DESIGN. **Implementation authorization:** None. **Primary owner:** Knowledge/Data Services.

## Purpose
Connect entities and time-aware relationships across projects, goals, missions, agents, tools, artifacts, evidence, decisions, devices and capabilities.

## Data model
Entity IDs and types; typed edges; source references; valid-time and recorded-time; confidence; sensitivity; access policy; version; provenance; supersession and contradiction links.

## Interfaces
Consumes authorized source events and reviewed records. Provides scoped graph query, neighborhood traversal, entity resolution, temporal query, relationship proposal and provenance lookup.

## Dependencies
Domain services remain authoritative. Graph is an indexed relationship layer, not a replacement for project, audit, memory, policy or mission stores.

## Security
Enforce access filters before ranking/traversal. Do not leak entity existence through error messages. External/unreviewed content remains untrusted. Graph similarity does not establish truth.

## Resource model
Index size, write amplification, query latency, cache and rebuild cost. Prefer simple relational/FTS representation until graph-specific workloads justify another database.

## Failures
Stale edge → mark stale; conflicting identities → preserve both and flag; index unavailable → query authoritative source where safe; provenance missing → block promotion to verified knowledge.

## Acceptance
Lineage completeness, temporal correctness, access isolation, entity conflict handling, index rebuild, and source deletion/retention propagation.
