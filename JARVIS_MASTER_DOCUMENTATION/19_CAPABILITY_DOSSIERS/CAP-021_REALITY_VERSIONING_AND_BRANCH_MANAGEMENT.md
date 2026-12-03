# CAP-021 — Reality Versioning and Branch Management

**Status:** APPROVED DESIGN. **Implementation authorization:** None. **Primary owner:** Data/Simulation.

## Purpose
Keep observed reality, hypothetical scenarios, architecture proposals, workspaces and historical states distinct and traceable.

## Branch classes
Observed snapshot, what-if scenario, design branch, implementation/work branch, historical branch. Every branch has immutable ID, parent, source hashes, creator, purpose, assumptions, validity interval and model/schema version.

## Interfaces
Consumes source snapshots, project/reality state and proposed changes. Produces semantic diffs, conflict reports, branch lineage and merge proposals.

## Governance
A simulation is never automatically merged into reality. Production mutation requires a separate approved work package. Policy, identity, approvals and audit cannot use last-write-wins conflict resolution.

## Failures
Stale base → conflict; missing parent → reject; source invalidated → mark branch stale; schema incompatible → migration proposal; merge rejected → retain branch history.

## Acceptance
Immutable lineage, deterministic diff, conflict detection, branch isolation, explicit merge approval and rollback.
