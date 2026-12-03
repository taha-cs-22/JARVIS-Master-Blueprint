# JVC-02 Creation District — Detailed Building Capability Blueprints

**Status:** APPROVED DESIGN. **Implementation authorization:** None.  
**Canonical district:** JVC-02. **Canonical building IDs:** JVC-02-B01 through JVC-02-B06. Older B-02-xx labels are aliases only.

## District contract
Creation transforms user-approved ideas into versioned artifacts. It consumes an approved proposal/work package, repository or project context, bounded tools, resource budget, and acceptance criteria. It emits artifacts, source diffs, tests, evidence, and release recommendations. It never independently publishes, deploys, spends, contacts customers, or changes production systems.

## JVC-02-B01 — Software Foundry
**Purpose:** Software engineering from intake through verified change.  
**Facilities:** Repository intake, architecture mapper, requirement tracer, code workspace, dependency inspector, test runner, static-analysis adapters, diff viewer, review queue, rollback workspace.  
**Workflow:** Inspect repository and working tree → map architecture and ownership → clarify requested behavior → draft work package → obtain approval → create isolated branch/worktree → implement bounded changes → run focused tests → inspect diff and security impact → report evidence.  
**Inputs:** Repository reference, approved scope, exact target paths, coding standards, dependency constraints, budget.  
**Outputs:** Commit-ready diff, tests, architecture notes, dependency/license delta, evidence manifest, rollback instructions.  
**Controls:** No broad staging, force push, production deployment, credential exposure, unapproved dependency installation, or writes outside approved paths.  
**Metrics:** Requirement coverage, test reliability, defect escape rate, change size, review findings, reproducibility, resource consumption.  
**Failure modes:** Dirty tree, ambiguous scope, failing baseline, dependency conflict, test harness unavailable, budget exhaustion. Stop and preserve state; do not “fix” unrelated defects silently.  
**Acceptance:** Reproducible patch; exact test report; no secret leakage; human-reviewed diff; rollback verified in a disposable copy.

## JVC-02-B02 — Product Factory
**Purpose:** Turn an approved product idea into a validated release candidate.  
**Facilities:** Opportunity intake, discovery, requirements studio, user-journey design, architecture desk, roadmap planner, work-package scheduler, quality gate, release dossier.  
**Stages:** Problem/evidence → customer/problem discovery → product brief → functional/non-functional requirements → experience design → architecture/security → milestones and budgets → implementation → verification → release candidate → human release decision.  
**Inputs:** Idea Workspace snapshot, approved assumptions, research evidence, constraints, target user, success metrics.  
**Outputs:** Product dossier, requirements, prototype, architecture, roadmap, artifact set, test and security reports, release notes.  
**Controls:** No purchases, subscriptions, domain registration, marketing, outreach, contracts, app-store publishing, or cloud deployment without separate explicit approval. Customer personas are hypotheses unless validated.  
**Metrics:** Evidence coverage, assumption burn-down, milestone reliability, escaped defects, validated user outcomes, total cost.  
**Acceptance:** Every stage has reviewable outputs; assumptions are labeled; release claims match evidence; user approves publication separately.

## JVC-02-B03 — Design Atelier
**Purpose:** Convert requirements into usable, accessible experience specifications.  
**Facilities:** Journey maps, interaction prototypes, component library, visual tokens, voice interaction scripts, accessibility review, responsive layout test bench.  
**Workflow:** Extract user goals → map primary/exceptional journeys → design information architecture → prototype states → test accessibility → compare alternatives → obtain approval.  
**Outputs:** Interaction spec, state diagrams, component inventory, design tokens, prototype assets, accessibility checklist, motion specification.  
**Controls:** Prototype does not imply implementation. Do not copy unlicensed reference assets. Visual design cannot alter approval semantics or locked interaction modes.  
**Metrics:** Task completion, error recovery, discoverability, cognitive load, accessibility coverage, visual consistency.  
**Acceptance:** User-reviewed prototype; critical flows have keyboard/voice/nonvisual alternatives; state transitions and empty/error states documented.

## JVC-02-B04 — Engineering Workshop
**Purpose:** Run controlled experiments and technical proofs.  
**Facilities:** Disposable workspaces, test fixtures, benchmark runner, simulation harness, artifact capture, cleanup verifier.  
**Workflow:** Define hypothesis → identify safe environment → declare inputs/seed/budget → isolate → run → capture logs/artifacts → reproduce → evaluate → destroy or archive according to policy.  
**Controls:** No live third-party targets, host mutation, privileged changes, or uncontrolled network egress. Environment isolation must be verified, not assumed.  
**Metrics:** Reproducibility, hypothesis resolution, runtime, resource use, cleanup completeness.  
**Acceptance:** Reproduction manifest; no uncontrolled side effects; resource budget respected; artifacts hash-verified.

## JVC-02-B05 — Quality Works
**Purpose:** Independently evaluate candidate artifacts against acceptance criteria.  
**Facilities:** Test plan registry, unit/integration/contract suites, security checks, performance and accessibility labs, regression dashboard, defect triage.  
**Workflow:** Resolve criteria → select test set → validate fixtures → execute → classify failures/skips → inspect coverage and false positives → produce gate result.  
**Controls:** Test success does not grant merge/release authority. A skipped test is not a pass. Test selection and environment must be explicit.  
**Metrics:** Coverage of requirements, defect detection, flaky rate, regression rate, test duration, evidence completeness.  
**Acceptance:** Reproducible command list, exact counts, failures/skips, environment, evidence, independent reviewer, unresolved-risk list.

## JVC-02-B06 — Artifact Vault
**Purpose:** Catalog and preserve generated artifacts and their lineage.  
**Facilities:** Artifact registry, content-addressed storage adapter, metadata index, retention controller, export builder, integrity verifier.  
**Records:** Artifact ID, type, owner, project/mission, source commit, creation time, schema version, content hash, sensitivity, license, provenance, retention, related approvals.  
**Controls:** Secrets and restricted incident evidence are excluded from ordinary project storage. Access is scope-checked. Hashes establish integrity, not truth or safety.  
**Metrics:** Retrieval success, integrity verification, lineage completeness, storage footprint, retention compliance.  
**Acceptance:** Every published artifact has owner, provenance, hash, access policy, retention rule, and export/recovery path.

## Proposed future concept — Device & Invention Factory
A Device & Invention Factory may be proposed as a future JVC-02 complex. It is not among the six canonical buildings in this document and has no canonical ID. Its proposed scope, safety limits, interfaces and staged lifecycle are defined in `DEVICE_AND_INVENTION_FACTORY_CONCEPT.md`. Registry inclusion requires a separate user-approved change.

## Cross-building handoff
Product Factory creates the product brief; Design Atelier produces interaction artifacts; Software Foundry implements; Engineering Workshop validates hypotheses; Quality Works independently verifies; Artifact Vault preserves outputs. Each handoff is a typed artifact reference, not an implicit permission transfer.
