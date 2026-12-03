# Incremental Implementation Roadmap — Phase 07

**Status:** Proposed sequencing only. **Implementation authorization:** None.

## 1. Sequencing principles
Stabilize trust, runtime ownership and contracts before adding visual or autonomous complexity. Build vertical slices with measurable acceptance. Reuse existing DODAIOS Desktop shell only after baseline/dependency audit. Do not rewrite the shell as a prerequisite.

## 2. Dependency-ordered phases
- **P0 — Baseline and safety:** repository inventory, working-tree preservation, host safety, dependency/license map, current tests/build baseline, backup, runtime/data/API/event map, security/permission posture, resource baseline, architecture drift report and a requirements-to-code matrix mapping every approved requirement to current code/tests/evidence/gaps.
- **P1 — Governance/runtime foundation:** identity, policy, approval, action gate, audit, singleton runtime, authenticated IPC and deterministic mocks.
- **P2 — Core conversation:** local wake path, audio state machine, STT/TTS adapter, Egyptian Arabic benchmark and accessible UI fallback.
- **P3 — Mission/agent execution:** work-package contracts, bounded agents/tools, isolation, cancellation, resource budgets and verification.
- **P4 — Knowledge/memory:** provenance, data sovereignty, knowledge graph and Hindsight adapter/mock conformance.
- **P5 — Desktop/experience:** DODAIOS reuse audit, voice Core, Idea Workspace, workspaces and City projection.
- **P6 — Civilization and domain worlds:** district/building registry, agent population, resource/economy views, specialist domains and product factory.
- **P7 — Simulation/evolution:** digital twins, reality branches, risk analysis, foresight and Meta-Architecture proposals.

This is a dependency proposal; exact phase contents and acceptance are governed by the current roadmap and explicit work packages.

OpenCode should proceed through already-authorized read-only/design phases without asking for approval after every completed phase. Implementation remains blocked until a specific work package is approved.

## 3. Gates between phases
Each phase requires source/requirement traceability, accepted dependencies, focused tests, security/privacy/accessibility/resource review, failure/recovery evidence and user acceptance. Passing a phase does not authorize the next phase.

## 4. P3 safety gate
P3 acceptance remains incomplete and host security validation is separate. Do not resume P3 or Sandbox work until the user reviews the separate read-only validation report and explicitly approves resumption.

## 5. Resource-aware sequencing
Avoid parallel heavyweight model/voice/rendering prototypes on the constrained target. Benchmark one candidate at a time. Prefer mock services and small local fixtures before real infrastructure.

## 6. Exit criteria
A phase exit report includes exact scope, commits, tests, failures/skips, environment, resource data, artifacts, open risks, rollback, documentation updates and explicit next-stage approval request.
