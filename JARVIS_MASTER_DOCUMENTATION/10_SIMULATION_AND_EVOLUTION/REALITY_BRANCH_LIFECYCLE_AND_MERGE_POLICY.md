# Reality Branch Lifecycle and Merge Policy

**Status:** APPROVED DESIGN baseline. **Implementation authorization:** None.

## 1. Branch classes
- Observed snapshot: immutable representation of source state at a timestamp.
- What-if branch: hypothetical parameter changes with no production write path.
- Design branch: proposed architecture/product state.
- Work branch: implementation workspace with explicit repository and commit boundary.
- Historical branch: retained prior state for audit/comparison.

## 2. Branch identity
Each branch records branch_id, parent snapshot/branch, source hashes, creator, purpose, assumptions, model/tool versions, validity interval, sensitivity, and immutable lineage.

## 3. Merge is a proposal
Simulation results never merge into observed reality automatically. A merge proposal contains semantic diff, affected entities, conflicting changes, evidence, uncertainty, risks, rollback, and explicit human approval. Production mutation is a separate authorized work package.

## 4. Conflict resolution
Detect concurrent edits, stale base, incompatible schema, policy changes, revoked capability, and source invalidation. Never use last-write-wins for policy, approvals, identity, audit, or user decisions. Require explicit resolution and preserve both histories.

## 5. Acceptance
Test branch isolation, replay determinism, invalid parent, stale base, conflicting edits, revoked capability, failed simulation, rejected merge, and rollback. No what-if branch may access live write credentials.
