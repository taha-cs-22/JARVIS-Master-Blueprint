# CAP-021 — Reality Versioning and Branch Management

**Status:** Approved design. **Implementation authorization:** None.  
**Owner:** Simulation/Versioning Platform. **Dependencies:** Digital Twin, Knowledge Graph, artifact storage, audit and governance.

## Mission
Represent alternative states, proposed futures, experiments and historical snapshots without confusing them with current reality. Enable safe exploration and comparison while preserving lineage and explicit merge control.

## Branch types
Historical snapshot; experiment branch; what-if scenario; project design alternative; proposed architecture branch; recovery snapshot; and approved release branch. Each type has distinct access, retention, data and merge policy.

## Snapshot contract
Stable ID, parent snapshot, scope, timestamp/timezone, author, entity versions, artifact references/hashes, assumptions, environment, source data versions, dependencies, policy context and provenance. A snapshot's completeness and consistency are declared.

## Branch lifecycle
Create from verified baseline → define purpose and scope → isolate → make versioned changes → run validation → compare with parent/siblings → resolve conflicts → produce merge proposal → obtain explicit approval → execute governed merge → verify and retain lineage.

## Merge rules
No blind last-write-wins for consequential state. Detect field-level conflicts, schema changes, permission drift, stale assumptions, deleted entities and dependency changes. Merge must include migration, backup, rollback and acceptance evidence. A simulation branch cannot directly write production.

## Authority
Branch creation may be allowed within approved scope; merge or production promotion requires explicit approval. Approval binds to exact branch version and target. Any subsequent material change invalidates it.

## Acceptance
Complete lineage, deterministic comparison, conflict detection, isolated execution, approval-bound merge, rollback and reproducible snapshot restore.
