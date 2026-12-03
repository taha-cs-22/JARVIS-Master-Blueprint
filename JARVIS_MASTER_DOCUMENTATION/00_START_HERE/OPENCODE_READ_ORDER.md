# OpenCode Read Order

This is a mandatory reading sequence, not a suggestion to skim filenames. Read the full documents and follow their references. When a file is marked summary/index, follow its linked detailed specification.

## 0 — Mandatory master handoff
Read `OPENCODE_MASTER_HANDOFF.md` first, then this entire sequence. It summarizes the product invariants but does not replace subsystem specifications.

## 1 — Authority and product intent
Root README; `00_START_HERE/README.md`; Documentation Index; Master Status; Documentation Rules; OpenCode Implementation Contract; Master Capability Registry; OpenCode First-Run Checklist; ADR-0001 through ADR-0018, plus historical 21-decision ADR crosswalk; Product Vision and Non-Negotiables; Product Requirements Detailed; Functional Requirements and Detailed Requirements; Non-Functional Requirements and Detailed Requirements; requirement traceability.

## 2 — Master architecture and experience
System Context and External Actors; Master System Architecture; JARVIS Master Architecture — Detailed System Blueprint; Architecture Principles and Invariants; Service Ownership and System Boundaries; Cross-Capability Integration Matrix; Voice-First Conversational Experience; Assistant Identity/Persona/Voice Governance; Egyptian Arabic STT/TTS Evaluation; Optional Voice Identity and Speaker Recognition Privacy Design; Wake Word/Audio/Privacy Pipeline; Voice Runtime and Dialogue State Machine; Energy Core and Visual Interaction; Visual Presence and Idea Workspace; Desktop Workspaces and Navigation; Accessibility/Notifications/Presence; Universal Interface and Device Ecosystem. Treat the three visibility modes as locked and the three presentation forms as a separate adaptive layer.

## 3 — Civilization City
Civilization City Master Blueprint v2.0; district/neighborhood directory; all district files in `03_CIVILIZATION_BLUEPRINT/DISTRICTS/`; specifically read detailed blueprints for JVC-00 Central Citadel, JVC-01 Intelligence, JVC-02 Creation, JVC-03 Simulation Worlds and JVC-04 Civilization, then the remaining district blueprints and JVC-Infinity Frontier. Read Building ID/Registry Convention; Building Blueprint and Lifecycle Standard; all 14 files in `BUILDING_BLUEPRINTS/`; City Layers and Spatial Coordinates; City Activity/Weather/Event Model; Living World Events and Civilization History; City Directors/Agent Population/Governance; City Transit/Exploration; Transit and Network Systems; Expansion and World Gate Governance; Civilization OS Economy/Transit/History; Digital Population and Agent Society; City Economy and Resource Exchange; City Projection Read Models; City Building Interaction/Dashboards; Special City Systems; Product Factory. Do not treat the City as execution authority.

## 4 — Capability dossiers
Read all 27 dossiers indexed in `19_CAPABILITY_DOSSIERS/README.md`, CAP-001 through CAP-027. For each, follow the referenced subsystem documents. Pay particular attention to CAP-018 Data Sovereignty, CAP-019 Evidence/Truth Provenance, CAP-024 Context Continuity, CAP-025 Capability Lifecycle/Compatibility and CAP-027 Meta-Architecture. Dossiers do not replace detailed subsystem contracts.

## 5 — Intelligence, agents, missions and specialist worlds
Professional Domain Intelligence Framework and all six domain playbooks/tool catalogs; dataset/reference catalog governance; benchmark task catalog and evaluation protocol; Agent Workforce and Organization; agent roles/team topology/independent review; Model Gateway and Inference Strategy; Mission and Work Package Lifecycle; Personal Operating System; Personal OS goals/projects/commitments; Opportunity Discovery; Business Intelligence/Venture Studio; Engineering/Experimental Lab; Threat Intelligence/Digital Protection; Personal Growth/Mastery; Knowledge Verification; Decision Intelligence; Human Attention Management.

## 6 — Data, memory, knowledge and evolution
Memory/Knowledge Architecture; Universal Knowledge Graph; Evidence Provenance; Temporal Intelligence and Time Model; Personal Data Sovereignty and Memory; Digital Legacy and Knowledge Preservation; Universal Context Continuity; Digital Twin and Continuous Evolution; What-if Scenario Engine; Reality Versioning and Branch Management; Reality Branch Lifecycle and Merge Policy; Systemic Risk and Cascade Analysis; Meta-Architecture. Understand provenance, freshness, confidence, sensitivity, authority and branch isolation.

## 7 — Security, governance and infrastructure
Read all documents under `03_TECHNICAL_DATA_ARCHITECTURE/`, `04_SECURITY_GOVERNANCE_RELIABILITY/`, `05_INFRASTRUCTURE_DEPLOYMENT_RESOURCE_ARCHITECTURE/`, `08_SECURITY_AND_GOVERNANCE/`, and `09_INFRASTRUCTURE_AND_RESOURCES/`. Include identity/access, policy/approval, zero-trust tools, secrets/supply chain, privacy/retention, audit, incident response, backup/recovery, Windows background runtime, Desktop attach/reconnect, workers, storage, network, providers, resource scheduling, installation/update, device integration and rollback.

## 8 — Contracts, diagrams, schemas and validation
Logical API Operation/Event Catalog; API/IPC/Error Contracts; Tool Registry; Event Envelope/Catalog; Policy/Approval/Action Gate; Agent/Mission/Work Package; Memory/Knowledge/Evidence; Device Context/Handoff; Resource Budget/Cost; Capability Version/Compatibility. Read all diagrams and all 47 JSON Schemas plus schema catalog. Read `FINAL_VALIDATION/VALIDATION_RUN_2026-12-03.md` for checks completed and outstanding gates. Read requirement traceability, acceptance catalog, quality gates, cross-document validation checklist, completeness/consistency reports, open decisions and release manifest.

## 8.5 — Historical source provenance
Read `90_SOURCE_ARCHIVES/SOURCE_ARCHIVE_REGISTER.md` and `SOURCE_TO_CANONICAL_CROSSWALK.md` to understand which documents are historical, reconstructed, expanded or superseded.

## 9 — Implementation planning and OpenCode gates
Phase 07 repository reuse and candidate assessments; Implementation Blueprint; component adoption strategy; Work Package and Approval Standard; Quality Gates and Runtime Acceptance; Runtime Architecture; Intelligence/Model Gateway; Agent Workforce/Orchestration; Memory/Knowledge Architecture; Master Dependency Sequence; Roadmap; OpenCode Phased Handoff; OpenCode Work Package Execution Protocol; first-run checklist.

## Mandatory behavior
- Read complete relevant documents, not just titles or generated summaries.
- Resolve conflicts using the authority order in the OpenCode Implementation Contract; record unresolved conflicts and ask the human owner.
- Verify current code, repository state, host security and environment before claiming implementation.
- Approved design is not implementation authorization.
- Present exact work-package scope, exclusions, dependencies, data classes, permissions, resource/cost budget, tests, evidence, rollback and stop conditions before coding.
- Stop at security/host safety gates. Do not resume P3/Sandbox until the separate security validation and explicit approval.
- Never silently change locked product decisions, policies, permissions, identity or approval behavior.


### Historical source reconciliation — mandatory before claiming source completeness

Read `90_SOURCE_ARCHIVES/SOURCE_ARCHIVE_REGISTER.md`, `SOURCE_TO_CANONICAL_CROSSWALK.md`, `ARCHIVE_TO_BLUEPRINT_RECONCILIATION.md` and `BATCH_01_06_SOURCE_INVENTORY_BASELINE.md`. Treat the inventory as source-volume evidence only. Registered Batch 01–08 historical source reconciliation is complete: Batch 01–06 source blocks have explicit dispositions (2,407/2,407 distinct blocks, including the separate 13-block Batch 03 Documentation Index version); the ten Batch 07–08 Markdown source documents were manually compared in full with canonical counterparts, with substantive content preserved and formatting/serialization differences only (byte identity is not claimed). Eleven Batch 02 owner decisions remain explicitly open under OD-031/OD-032. Do not silently resolve or renumber them. For current source status, read Batch 90 reports and `FINAL_VALIDATION/VALIDATION_RUN_2026-12-03.md`. Do not repeat completed historical reconciliation; proceed to independent final validation. Preserve the explicit host-security/P3 gate and do not import host incident artifacts into this repository.


### Batch 01 closure evidence

Before relying on Batch 01 as reconciled, read Batch Completion Reports 61–71 and Batch 71's manifest verification. All 598 historical Markdown blocks have explicit dispositions; all 11 JSON manifest file records match the original ZIP by path, byte size, whitespace word count and SHA-256. This is source reconciliation evidence, not implementation or final release evidence.


### Batch 90 — current source closure and validation handoff

Before further work, read:
- `BATCH_COMPLETION_REPORTS/BATCH_90_BATCH03_DOCUMENTATION_INDEX_VERSION_RECONCILIATION.md`
- `BATCH_COMPLETION_REPORTS/BATCH_90_BATCH01_08_SOURCE_RECONCILIATION_CLOSURE.md` (if present; otherwise rely on the individual Batch 59–89 reports and Master Status)
- `FINAL_VALIDATION/VALIDATION_RUN_2026-12-03.md`
- `FINAL_VALIDATION/JSON_SCHEMA_VALIDATION_REPORT.md`
- `FINAL_VALIDATION/CROSS_DOCUMENT_VALIDATION_CHECKLIST.md`

Batch 01–08 source reconciliation is complete for the registered source set. The next work is independent final validation: full-repository links/anchors, global stable IDs and requirement-to-acceptance traceability, dependency cycles and semantic contradictions, formal JSON Schema Draft 2020-12 meta-validation plus instance fixtures, API/event consumer compatibility and migration tests, specialist references/benchmarks, license/consent review, reproducible release snapshot and human approval. Preserve OD-031/OD-032 as unresolved owner decisions. No implementation or host/P3/Sandbox authorization is implied.
