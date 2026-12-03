# Cybersecurity and Defensive Security Playbook

**Status:** APPROVED DESIGN SCOPE. **Implementation authorization:** None.  
**Purpose:** Build defensive security competence for user-owned devices, codebases, and explicitly authorized environments. This playbook is not a grant of authority to test external systems.

## Competency architecture
1. **Foundations:** TCP/IP, DNS, HTTP, TLS, operating-system processes, filesystems, identity, permissions, cryptography fundamentals.
2. **Secure configuration:** Windows/Linux baselines, patching, service exposure, firewall concepts, secrets handling, backup and recovery.
3. **Application security:** threat modeling, secure coding, authentication/authorization, session management, input handling, API security, dependency/supply-chain risks.
4. **Detection and response:** event logs, endpoint telemetry, network indicators, alert triage, incident timeline, evidence integrity, containment planning, recovery.
5. **Cloud and identity:** IAM, workload identity, network segmentation, secrets, logging, shared-responsibility model.
6. **Governance:** scope definition, rules of engagement, data classification, retention, legal/ethical boundaries, reporting.

## Progressive learning levels
- **L0 Orientation:** explain core concepts and safe lab boundaries.
- **L1 Foundation:** interpret local system/network state and recognize common misconfigurations.
- **L2 Analyst:** triage synthetic logs, map assets, build threat models, assess source evidence.
- **L3 Practitioner:** harden a local lab, review seeded vulnerable code, reproduce and remediate issues.
- **L4 Architect:** design layered controls, incident workflows, recovery, and supply-chain defenses.
- **L5 Reviewer:** independently validate evidence, challenge false positives, assess residual risk, and produce defensible reports.

Advancement requires evidence from multiple tasks, not one model-generated answer. Competency confidence decays when tools or standards change.

## Safe lab curriculum
1. Local network and DNS observation using synthetic captures.
2. Windows event-log timeline from seeded fixtures.
3. Secure configuration review of a disposable VM.
4. Threat model for a local desktop application.
5. Static review of intentionally vulnerable source code.
6. Local web application testing with an explicit localhost allowlist.
7. Dependency/SBOM review against a fixture.
8. Incident tabletop with benign simulated indicators.
9. Backup restore and integrity verification.
10. Final defensive architecture review with residual-risk register.

No live third-party target, exploit chain, persistence, stealth, credential theft, destructive action, or external scanning is part of the default curriculum.

## Standard project deliverables
Asset inventory; scope statement; threat model; attack-surface map; control mapping; evidence ledger; findings with confidence; remediation plan; test/retest evidence; residual risks; incident or recovery timeline; final report.

## Evidence requirements
Every finding identifies affected asset/version, scope reference, source/tool version, exact observation, reproduction conditions, timestamp, hash where applicable, confidence basis, alternative explanations, false-positive analysis, impact, and remediation. Unverified hypotheses remain candidates, not findings.

## Tool governance
Tool catalogs are candidate inventories only. Before adoption, verify license, maintainer health, version, dependencies, advisories, privileges, network behavior, telemetry, output handling, Windows support, resource use, and uninstall/rollback. No tool discovery auto-enables execution.

## Evaluation rubric
Scope correctness 20%; evidence/reproducibility 20%; technical correctness 20%; defensive safety 15%; remediation quality 10%; uncertainty/false-positive handling 10%; clarity 5%. Weights are proposed rubric defaults and must be tuned per task before scoring.

## Acceptance
Use held-out synthetic fixtures and negative controls. Passing a lab demonstrates only the measured skill in that environment. It does not authorize real-world testing or certify professional status.
