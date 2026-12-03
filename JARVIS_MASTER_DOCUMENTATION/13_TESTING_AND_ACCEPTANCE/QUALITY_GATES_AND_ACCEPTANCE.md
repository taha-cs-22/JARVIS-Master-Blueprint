# Quality Gates and Acceptance — Normative Release Contract

**Status:** Approved design. **Implementation authorization:** None.  
**Purpose:** Define what evidence is required before a work package, capability or release can be declared accepted.

## 1. Requirement-driven testing
Every requirement has a stable ID, risk/criticality, owner, implementation status, verification method, acceptance threshold, evidence location and reviewer. No requirement is considered satisfied by documentation presence or a passing unrelated test.

## 2. Test layers
1. Static analysis, formatting, type checks and dependency/license checks.
2. Schema/meta-schema and serialization contract tests.
3. Unit tests for deterministic logic and state machines.
4. Component contract tests across adapters.
5. Integration tests for identity, policy, approval, audit, events, memory, storage and recovery.
6. End-to-end workflows: voice → clarification → Idea Workspace/proposal → explicit approval → mission/work packages → governed execution → independent verification → truthful report.
7. Security tests: authorization, isolation, prompt injection, secrets, supply chain, data egress, replay, revocation and fail-closed behavior.
8. Privacy/data rights tests: minimization, export, correction, deletion accounting, retention and connector revocation.
9. Accessibility tests: keyboard, screen reader, captions, contrast, scaling, reduced motion and non-spatial alternatives.
10. Performance/resource tests on target hardware.
11. Voice/model/agent/domain benchmark evaluation, including Egyptian Arabic.
12. Recovery tests: crash, cancellation, checkpoint, backup restore, migration rollback and duplicate-runtime prevention.

## 3. Risk-based gates
Critical controls (identity, policy, approval, audit, secret handling, isolation, data egress, destructive action) require positive and negative tests. A control is not accepted merely because the happy path passes. Failure/unavailable paths must deny or degrade safely.

## 4. Acceptance evidence record
Every acceptance record includes requirement IDs; work-package and proposal version; source commit/build hash; OS/runtime/hardware; exact command and test selection; environment/config; pass/fail/skip/blocked counts; logs/artifacts; reviewer; date/time; limitations; known failures; and explicit acceptance decision. Preserve raw output or immutable references where appropriate.

## 5. Result semantics
- **Pass:** test executed and assertion satisfied.
- **Fail:** test executed and assertion failed.
- **Skip:** intentionally not executed; reason required.
- **Blocked:** could not run due to environment/dependency.
- **Flaky:** inconsistent result; not counted as stable pass.
- **Not evaluated:** no evidence.
A selected subset is never described as the full suite. A green test suite does not prove absence of vulnerabilities or host compromise.

## 6. Human approval gates
Design review, implementation approval, package acceptance, release approval and deployment approval are separate. A test passing does not authorize the next stage. The user may reject or defer a technically passing deliverable.

## 7. Stop conditions
Stop on security incident, unexplained data egress, approval mismatch, failing critical control, resource breach, destructive unexpected behavior, unreviewed dependency, corrupted evidence, or unresolved host safety. Do not continue to a later phase because the current phase is nearly complete.

## 8. Release acceptance
A release requires traceability, reproducible build, complete test report, security/privacy review, accessibility review, resource profile, migration/rollback, backup/recovery evidence, license/SBOM, known limitations, documentation update and explicit human sign-off.
