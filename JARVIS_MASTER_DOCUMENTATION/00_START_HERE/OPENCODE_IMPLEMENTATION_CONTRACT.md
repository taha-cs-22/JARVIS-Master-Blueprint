# OpenCode Implementation Contract

**Purpose:** Mandatory operating contract for any coding agent consuming this repository. This document does not itself authorize implementation.

## Authority and precedence
1. Human owner decisions and explicit approvals.
2. Security, governance, and approval specifications.
3. Architecture Decision Records and locked product decisions.
4. Product requirements and subsystem contracts.
5. Roadmap and work-package definitions.
6. Implementation notes and technology assessments.

When documents conflict, do not silently choose. Record the conflict and ask the owner unless authority is already unambiguous.

## Mandatory reading
Read the complete Start Here set, product foundation, master architecture, ADRs, voice/experience, city, technical/data, security, infrastructure, intelligence/agents, missions, simulation, visual engine, roadmap, tests, operations, schemas, traceability, and validation. Follow the read-order file. Do not infer requirements from filenames.

## Product invariants
- Local-first personal desktop operations platform, not a generic chatbot.
- Voice-first natural conversation; Egyptian Arabic and Arabic/English code-switching are first-class.
- Local wake-word direction; background runtime after user logon; UI does not auto-open.
- Autonomy is Suggest. Research, analysis, and proposals are allowed within existing access; execution and consequential actions require explicit approval.
- Immersive, Compact, and Hidden visibility modes are locked. Hidden never opens a window.
- Energy Core, Holographic Avatar, and Hybrid are presentation identities. Adaptive switching cannot alter identity, persona, voice, memory, permissions, or approval.
- Idea Workspace supports collaborative design; work-package generation/execution follows explicit approval.
- JARVIS City is a projection of real runtime/read-model state, not a separate authority or fabricated command center.
- Agent consensus and model confidence are advisory; policy, approval, and audit are authoritative.
- Documentation approval is not implementation authorization.

## Before code changes
Produce a scoped work package: objective, files/modules, exclusions, dependencies, data classes, tools, permission ceiling, resource budget, acceptance tests, evidence, stop conditions, rollback, and required approval. Compare proposal with current code and reuse strategy. Do not start until explicit approval covers the exact work.

## Repository and host safety
Inspect branch, working tree, baseline, and tests. Never overwrite user work or use broad destructive commands. No secrets, personal data, incident evidence, suspicious binaries, or credentials in Git. Do not resume blocked host operations or P3 tasks while security/acceptance gates remain unresolved.

## Technology adoption
Candidates are not selections. Verify exact version, license, maintenance, dependencies, advisories, data egress, Windows compatibility, resource profile, and rollback. Do not install dependencies, start services, download models, create cloud resources, or incur cost without approval.

## Execution discipline
Use small commits and explicit paths. Keep deterministic mocks. Enforce single runtime ownership and adapter boundaries. Never bypass policy/approval/audit. Fail closed on missing authorization. No autonomous permission expansion, policy mutation, self-approval, or hidden external actions.

## Reporting and stop conditions
Report exact files, commands, test selection, pass/fail/skip counts, environment, evidence, limitations, and risks. Stop for scope ambiguity, conflicting requirements, unexpected security findings, unplanned network/cost, destructive actions, failed controls, resource guard breaches, or a need to change locked decisions.
