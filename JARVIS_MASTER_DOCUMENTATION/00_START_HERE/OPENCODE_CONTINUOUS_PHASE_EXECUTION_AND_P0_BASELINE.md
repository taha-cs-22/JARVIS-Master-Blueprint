# OpenCode Continuous Phase Execution and P0 Baseline Policy

**Status:** Approved operating constraint. **Implementation authorization:** None.  
**Purpose:** Allow OpenCode to progress through authorized phases without unnecessary pauses while preserving human control over product/code/policy changes.

## 1. Continue without unnecessary stopping
OpenCode should continue phase-to-phase through authorized, non-destructive work—repository inspection, read-only research, architecture analysis, documentation, traceability, test planning and reporting—without asking the user to approve every small step. After a phase passes its documented gate, proceed to the next already-authorized phase unless a blocker or human decision is required.

This continuity is not blanket implementation permission.

## 2. Mandatory P0 baseline before product changes
Before changing product code or architecture, complete a read-only P0 baseline:
- Repository identity, branch, commit, working-tree state and user changes.
- Module/file inventory and architecture map.
- Dependency and license inventory.
- Current test selection, exact commands, pass/fail/skip/blocked counts.
- Build/type/lint baseline.
- Runtime/process/startup/IPC map.
- Data stores, schemas, APIs/events and state ownership.
- Security posture, permissions, secret handling and external data flows.
- Resource/hardware baseline.
- Requirements-to-code traceability matrix mapping every approved requirement to current code, tests, evidence, missing implementation and conflicts.
- Architecture drift and duplicate-ownership report.

Do not change code while establishing this baseline. Preserve all existing work and evidence.

## 3. After P0
Produce a gap analysis and dependency-ordered work-package proposals. Continue research and documentation automatically within scope. Stop before implementation until the user explicitly approves the exact work package and action class.

## 4. No self-development or authority changes
OpenCode must not independently change product vision, scope, identity, persona, voice, permissions, policy, autonomy, approval, trust roots, data retention, security controls or architecture invariants. It may recommend changes with evidence; the user decides.

## 5. Phase completion and continuation
Each phase reports scope, artifacts, validation, tests, open risks, resource use and next dependencies. If the phase gate passes and next phase is already authorized for read-only/design work, continue. Do not stop merely to ask “shall I continue?” after every phase.

## 6. Stop conditions
Stop and request human decision for: security/host incident; destructive action; missing approval; product scope change; policy/permission change; paid resource or external service; unapproved network/data transfer; unsafe physical-world activity; resource budget breach; material source conflict; or failed critical acceptance gate.

## 7. Current project-specific block
P3/Windows Sandbox remain blocked pending separate host security validation and explicit user resumption approval. OpenCode may continue documentation and read-only planning unrelated to the blocked host operations, but must not bypass this gate.
