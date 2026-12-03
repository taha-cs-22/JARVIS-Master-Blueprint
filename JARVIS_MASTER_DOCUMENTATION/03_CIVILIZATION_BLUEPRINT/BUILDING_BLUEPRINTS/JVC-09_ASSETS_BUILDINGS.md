# JVC-09 Assets District — Detailed Building Capability Blueprints

**Status:** APPROVED DESIGN. **Implementation authorization:** None.  
**Canonical district:** JVC-09. **Canonical building IDs:** JVC-09-B01 through JVC-09-B06.

## District contract
Assets District manages user-owned projects, artifacts, capabilities, resource allocations, and digital legacy. It distinguishes asset metadata from the underlying authoritative content and respects user data sovereignty.

## JVC-09-B01 — Project Estates
Registers projects, goals, milestones, dependencies, repositories, owners, sensitivity, and status. Project records link to missions and artifacts but do not own their execution. Acceptance: stable IDs, access isolation, status provenance.

## JVC-09-B02 — Artifact Gallery
Provides discoverable views of documents, code artifacts, designs, reports, benchmark outputs, and release packages. Every artifact has hash, source, version, license, owner, sensitivity, and retention. Acceptance: integrity check and lineage navigation.

## JVC-09-B03 — Capability Registry Annex
Presents the capability catalog, version compatibility, lifecycle state, owners, and dependency graph. Authoritative lifecycle transitions remain in Civilization OS and Governance services. Acceptance: stale and incompatible capability status is explicit.

## JVC-09-B04 — Resource Treasury
Displays budgets, reservations, consumption, forecasts, and cost allocations. It is a read model over the resource manager; it cannot transfer funds, purchase services, or increase budgets. Acceptance: measured/estimated values are distinct and reconcile to usage records.

## JVC-09-B05 — Digital Legacy Archive
Preserves user-selected knowledge, decisions, project artifacts, and history for long-term retrieval/export. Supports checksums, portable formats, retention, redaction, and restore. Acceptance: export completeness and integrity verified; excluded data reported.

## JVC-09-B06 — Ownership and Provenance Registry
Tracks who owns or controls each asset, source lineage, licenses, permissions, dependencies, and downstream use. Ambiguous ownership blocks external publication. Acceptance: license/source gaps surfaced before distribution.
