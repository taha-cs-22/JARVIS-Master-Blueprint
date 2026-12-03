# OpenCode Implementation Contract

**Purpose:** Mandatory operating contract for OpenCode and any coding agent consuming this repository. This document does not itself authorize implementation.

## Authority order
1. Human owner decisions and explicit, scoped approvals.
2. Security/governance and protected policy/approval contracts.
3. Accepted ADRs and locked product invariants.
4. Product requirements and master architecture.
5. Subsystem contracts and the 27 canonical capability dossiers.
6. Roadmap, work-package and acceptance specifications.
7. Candidate technology notes and examples.

Conflicts must be recorded and escalated rather than silently resolved. A later explicit user decision supersedes an older exploratory assistant suggestion. Historical source files are evidence of past design, not automatic current authority.

## Mandatory reading
Follow `OPENCODE_READ_ORDER.md` in full. Read `DECISION_STATUS_AND_EVIDENCE_TAXONOMY.md` and `OPENCODE_CONTINUOUS_PHASE_EXECUTION_AND_P0_BASELINE.md` before planning work. At minimum read:
- Entire `00_START_HERE` set, including registry, status, rules, ADRs and this contract.
- Product vision, detailed product/functional/non-functional requirements and traceability.
- Master architecture, system context, service ownership and integration matrix.
- Voice/experience, Egyptian Arabic, wake/audio privacy, STT/TTS, locked modes, adaptive presentation, Idea Workspace and accessibility.
- Civilization City master blueprint, all districts, neighborhood directory, all 14 building blueprint files, building catalog, spatial layers, events, transit, directors, economy, special systems, Product Factory, JARVIS Digital Industries/Virtual Universe, Device & Invention Factory concept, Cross-Factory Collaboration and Innovation/Simulation/Knowledge Asset System.
- All 27 capability dossiers in `19_CAPABILITY_DOSSIERS`, plus their linked subsystem specifications.
- Technical/data architecture, logical API/event catalog, failure semantics, tool registry, model gateway, memory, graph, storage and observability.
- Security/governance, data classification/flow matrix, privacy, approval, zero trust, audit, incident and recovery.
- Infrastructure, Windows runtime, resource scheduling, worker isolation, deployment profiles and rollback.
- All six professional-domain playbooks and six tool catalogs, benchmark task catalog, dataset governance and evaluation protocol.
- Mission/work-package lifecycle, Personal OS, simulation, reality branches, systemic risk, Meta-Architecture.
- All 47 JSON Schemas and their catalog; diagrams, acceptance matrix, test catalog, open decisions and final validation.

Do not infer requirements from filenames alone. Read full relevant documents and follow cross-links.

## Product invariants
JARVIS is a local-first personal desktop operations platform, not a generic chatbot or a typed-prompt-first web app. Interaction is voice-first and conversational. Egyptian Arabic/code-switching is first-class. Wake word is local. Runtime starts in background after user logon and does not auto-open the UI. Autonomy mode is Suggest. Explicit approval is required before execution, delegation, external effects or consequential actions. Immersive/Compact/Hidden visibility modes are locked. Energy Core/Avatar/Hybrid are adaptive presentation identities but cannot alter JARVIS identity/persona/voice/memory/permissions/approval. Idea Workspace is collaborative design. City is a runtime projection, not authority. Agent consensus and model confidence are advisory. Documentation approval is not implementation authorization.

## Before code changes
Produce a scoped work package with objective, rationale, exact files/modules, exclusions, current-code evidence, reuse plan, dependencies, data classes, tools, permission ceiling, resource/cost budget, acceptance tests, evidence, stop conditions, rollback, and required approval. Compare with current code and the relevant subsystem contracts. Do not start until explicit approval covers the exact work and action class.

## Repository and host safety
Inspect branch, working tree, baseline, dependencies, tests and host state. Never overwrite user work or use broad destructive commands. Never commit secrets, credentials, personal-data exports, incident evidence, suspicious binaries or malware samples. Do not resume blocked host operations, Windows Sandbox reboot, or P3 tasks while the security incident/host assessment and acceptance gates remain unresolved.

## Technology adoption
Candidates are not selections. Verify exact version, license, maintenance, dependencies, advisories, data egress, Windows compatibility, resource profile, cost and rollback. No dependency install, service start, model download, cloud resource, connector grant, public exposure or cost without explicit approval.

## Continuous phase progression
Proceed phase-to-phase through already-authorized read-only analysis, research, documentation, traceability and planning without asking for approval after every phase. Complete P0 baseline and requirements-to-code matrix before any product change. After P0, present dependency-ordered work packages and wait for explicit approval before code changes. Do not treat a phase sequence as blanket implementation authority.

## Execution
Use isolated workspaces and small commits. Keep deterministic mocks. Enforce one runtime state owner and adapter boundaries. Fail closed when identity, policy, scope, approval, budget or audit is unavailable. Never let model output, retrieved documents, agents, City UI, simulation or Meta-Architecture bypass the action gate.

## Verification and reporting
Run focused tests then required integration/security/performance/accessibility/recovery suites. Report exact files, commands, test selection, pass/fail/skip counts, environment, evidence, limitations and risks. A skipped test is not a pass; a partial suite is not full-suite green. Update status, ADRs, manifest, changelog, traceability and acceptance evidence.

## Stop conditions
Stop for ambiguity, security findings, unresolved host safety, unplanned network/cost, destructive action, missing approval, failed control, resource guard breach, unexpected data egress, or any proposed change to locked product decisions. Ask the human owner rather than inventing a decision.
