# OpenCode First-Run Checklist

**Status:** REQUIRED handoff procedure. **Implementation authorization:** None.

## 1. Read and understand the specification
- [ ] Read the complete OpenCode Read Order.
- [ ] Read the Master Capability Registry and all 27 capability dossiers.
- [ ] Read all relevant subsystem specifications, ADRs, schemas and acceptance criteria.
- [ ] Record ambiguities, contradictions and missing evidence. Do not resolve silently.

## 2. Establish the real implementation baseline
- [ ] Identify exact repository root, branch, commit and working-tree state.
- [ ] Inventory languages, entry points, runtime processes, UI shell, services and tests.
- [ ] Map current code to the documented capability/service registry.
- [ ] Label each item Implemented, Partial, Missing, Unsafe, Blocked or Unknown.
- [ ] Cite exact paths/symbols/tests for every implementation claim.

## 3. Preserve user work and security
- [ ] Inspect staged/unstaged/untracked files before any change.
- [ ] Verify no credentials, secrets, personal exports, suspicious binaries or incident evidence are staged.
- [ ] Check current host safety and security-incident disposition from fresh evidence.
- [ ] Do not resume P3/Sandbox or host-mutating operations while the incident/host gate remains unresolved.
- [ ] Never kill broad process groups or disable security controls to make tests pass.

## 4. Verify product invariants
- [ ] Voice-first conversational workflow; Egyptian Arabic first-class.
- [ ] Local wake word.
- [ ] Runtime starts after user logon in background; no automatic UI opening.
- [ ] Suggest autonomy; explicit approval before execution/delegation/consequential actions.
- [ ] Immersive, Compact and Hidden visibility modes remain locked.
- [ ] Energy Core/Avatar/Hybrid are presentation identities only; no identity/permission/policy changes.
- [ ] Idea Workspace is collaborative design; explicit approval precedes work packages.
- [ ] City is a runtime projection, not execution authority.
- [ ] Simulation and reality branches are production-read-only.
- [ ] Meta-Architecture cannot self-approve or change protected policy/permissions.

## 5. Produce architecture gap analysis
For each capability, record current code coverage, service owner, interface, data model, dependency, permission boundary, resource profile, lifecycle, failure behavior, tests and gap. Identify duplicate authorities and avoid creating parallel services where a working service already exists.

## 6. Propose one bounded work package
Include objective, exact files, exclusions, existing components to reuse, new dependencies, data flows, data classes, external destinations, permissions, resource/cost budget, tests, evidence, stop conditions and rollback. Separate documentation work from code changes.

## 7. Obtain explicit approval
Do not implement until the human owner approves the exact work package and action scope. Approval is invalidated by material changes to target, tools, data destination, permissions, budget or action class. Silence, prior design approval, agent consensus and model confidence are not approval.

## 8. Execute incrementally
Use isolated branches/workspaces, deterministic mocks, small commits and reviewable diffs. No unapproved dependency install, cloud service, model download, connector activation, public exposure, purchase, credential access or production deployment.

## 9. Verify and report
Run focused tests then required integration/security/performance/accessibility/recovery tests. Report exact commands, environment, commit, counts, failures/skips, evidence artifacts, limitations and residual risks. Do not call partial green a full pass.

## 10. Update handoff
Update implementation status, ADRs, manifest, changelog, traceability, acceptance evidence and rollback notes. Confirm secrets and sensitive evidence are not staged. Wait for explicit human release/deployment approval.

## Mandatory stop conditions
Unresolved host security incident; missing approval; ambiguous target/scope; policy/audit failure; unexpected egress/cost; destructive action; resource guard breach; failed isolation; secret exposure; unplanned change to locked product invariants.
