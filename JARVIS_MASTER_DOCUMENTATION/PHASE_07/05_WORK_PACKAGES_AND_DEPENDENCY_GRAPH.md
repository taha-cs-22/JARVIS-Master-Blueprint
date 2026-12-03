# Work Packages and Dependency Graph — Phase 07

**Status:** Planning contract. **Implementation authorization:** None.

## 1. Work package fields
Every package declares ID/version, objective, user value, source requirements, exact scope/files/modules, explicit exclusions, current-code evidence, reuse decision, owner/agent roles, dependencies, data classes, permission ceiling, tool allowlist, resource/cost budget, environment, test plan, acceptance evidence, rollback, stop conditions and approval reference.

## 2. Dependency graph
Represent packages as a directed acyclic graph where possible. Each edge records prerequisite, interface contract, expected artifact, version and failure impact. Detect cycles, missing owners, incompatible versions, parallel writes and resource contention before dispatch. If a true cycle exists, split the work into a staged contract/bootstrap sequence and document why.

## 3. Readiness gate
A package is Ready only when scope is unambiguous; baseline is captured; required source docs/ADRs are read; dependencies are accepted; environment and security are safe; data/permissions are defined; tests are reproducible; resource budget fits; rollback is viable; and the user has approved the exact package.

## 4. Parallelization
Parallel work is allowed only for independent artifacts with non-overlapping ownership and stable contracts. Shared schema, policy, runtime lifecycle and data migrations are serialized. Agent consensus does not resolve conflicting outputs; a human or independent owner reviews.

## 5. Execution lifecycle
Draft → Review → Awaiting Approval → Approved → Ready → Running → Verification → Accepted/Rejected/Blocked/Cancelled. State changes include actor, reason, time, version and audit reference. Material scope changes return to approval.

## 6. Completion semantics
A package is not complete because code was written or a command exited zero. Completion requires all acceptance criteria, exact test selection/results, review, known limitations, artifacts, rollback evidence and user acceptance where required.

## 7. Current project gate
P3 and Windows Sandbox remain blocked pending separate host security validation and explicit resumption approval. Do not create implementation packages that depend on that gate being cleared.
