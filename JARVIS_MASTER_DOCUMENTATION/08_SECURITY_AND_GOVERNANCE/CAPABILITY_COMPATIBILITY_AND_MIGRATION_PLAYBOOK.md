# Capability Compatibility and Migration Playbook

**Status:** APPROVED DESIGN baseline. **Implementation authorization:** None.

## 1. Capability descriptor
Every capability has stable ID, semantic version, owner, purpose, interfaces, schema refs, dependencies, permissions requested, data classes, resource profile, lifecycle state, support window, deprecation plan, and acceptance evidence.

## 2. Compatibility classes
Compatible patch: bug/security fix without contract change. Compatible minor: additive optional fields or new non-breaking operations. Breaking major: removed/renamed fields, changed semantics, permissions, data ownership, event meaning, or failure behavior. Security policy changes are never treated as ordinary semver compatibility.

## 3. Activation gate
Validate dependencies, schema compatibility, license/security status, resource capacity, data migration, permissions, rollback, tests, and human approval. A capability in Proposed/Reviewed state cannot be invoked.

## 4. Migration sequence
Inventory consumers → snapshot data → define transform → validate on copy → dual-read only when safe → migrate bounded cohort → verify invariants → monitor → complete or rollback. Avoid dual-write unless conflict semantics are explicit.

## 5. Deprecation
Announce replacement and deadline; identify dependents; provide migration guide; block new use when appropriate; preserve audit/history; remove only after compatibility window and approval.

## 6. Meta-architecture boundary
JARVIS may detect drift and propose migration. It cannot approve activation, change policy, grant permissions, rotate trust roots, or self-deploy a new capability.
