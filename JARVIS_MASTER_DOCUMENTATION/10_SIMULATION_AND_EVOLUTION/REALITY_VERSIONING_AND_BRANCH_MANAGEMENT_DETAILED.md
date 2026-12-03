# Reality Versioning and Branch Management — Detailed Specification

**Status:** APPROVED DESIGN SCOPE. **Implementation authorization:** None.

## Purpose
Compare alternative futures, architecture designs, project plans, and configurations without confusing a hypothetical branch with current reality.

## Branch types
Observed baseline; proposed branch; simulation branch; approved target; execution branch; archived branch. Each has an explicit type and status. A simulation branch cannot be represented as deployed reality.

## Branch metadata
Branch ID, parent snapshot, author, creation time, purpose, changed entities, assumptions, evidence set, schema/model versions, confidence, scope, approval reference, status, and merge policy.

## Diff and merge
Show semantic differences: capabilities, contracts, dependencies, permissions, resources, risks, and outcomes. A merge proposal lists conflicts, migrations, and irreversible effects. Never auto-merge conflicting policies, permissions, or authoritative records.

## Reality boundary
The observed baseline is a versioned knowledge snapshot, not omniscient truth. Unknowns and stale observations remain explicit. Simulation never writes to live state. Approved target does not imply execution permission.

## Rollback
Rollback creates a new forward event or restore operation; it does not erase audit history. Data migrations require backup, compatibility review, and explicit approval.

## Acceptance
Branch isolation, reproducible replay, semantic diff accuracy, conflict resolution, approval linkage, and rollback integrity are tested.
