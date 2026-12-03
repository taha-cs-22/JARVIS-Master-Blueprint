# JVC-02 Creation District — Building Capability Blueprints

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

## B-02-01 Software Foundry
**Owner:** Engineering Orchestrator. Codebase analysis, requirements mapping, architecture proposals, isolated changes, tests, review. Inputs: approved repository/work package. Outputs: diffs, tests, artifacts, evidence. No broad staging, force push, deployment, or unapproved secret handling. Acceptance: reproducible diff, tests, security review, rollback.

## B-02-02 Product Factory
**Owner:** Product Orchestrator. Discovery, requirements, UX, architecture, planning, build, test, release readiness. Inputs: approved idea/evidence. Outputs: product dossier and versioned artifacts. Publication, purchases, deployment, outreach require separate approval. Acceptance: stage-gate traceability and release manifest.

## B-02-03 Design Atelier
**Owner:** Experience Design Service. User journeys, information architecture, prototypes, design tokens, accessibility. Inputs: requirements, device capabilities, preferences. Outputs: design specs/prototypes. Mockups are not proof of implemented behavior. Acceptance: user review, accessibility, design consistency.

## B-02-04 Engineering Workshop
**Owner:** Experiment Manager. Sandbox setup, benchmarks, controlled experiments, artifact capture. Inputs: approved experiment specification. Outputs: reproducibility package/report. No live third-party targets or host mutation without scope. Acceptance: isolation, cleanup, reproducibility, resource budget.

## B-02-05 Quality Works
**Owner:** Quality Service. Test plans, contract/regression/security/performance/accessibility review. Inputs: candidate artifact and acceptance criteria. Outputs: test evidence/gate result. Test success does not grant release approval. Acceptance: exact test selection, evidence, failures/skips, reviewer.

## B-02-06 Artifact Vault
**Owner:** Artifact Registry. Artifact IDs, hashes, metadata, lineage, retention, export. Inputs: approved outputs. Outputs: immutable artifact references. Exclude secrets and sensitive data unless a protected store is separately designed. Acceptance: checksum, access, retention, export.
