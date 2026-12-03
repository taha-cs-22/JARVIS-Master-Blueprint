# Product Factory — Detailed Operating Specification

**Status:** Approved design concept within JVC-02 Creation District. **Implementation authorization:** None.  
**Role:** Governed product lifecycle system for transforming an accepted idea into a validated and maintainable product.

## 1. Mission and boundary
Product Factory provides an end-to-end production line for software, AI systems, desktop tools, digital services and other approved products. It connects the user's idea to research, requirements, design, architecture, engineering, quality, release and operations. It is not an autonomous startup, purchasing agent, deployment service or authority to publish.

## 2. Intake and discovery
Capture problem, target user, current workaround, desired outcome, constraints, success evidence, context, source references and assumptions. Separate user statements from assistant hypotheses. Research market/technical feasibility and identify unknowns. No fabricated customer interviews, traction, market sizing or competitor facts.

## 3. Product definition
Produce a Product Brief containing problem statement, target users, use cases, value proposition, goals, non-goals, functional requirements, non-functional requirements, accessibility, data classification, privacy expectations, constraints, risks, metrics and acceptance criteria. Resolve material ambiguity before architecture.

## 4. Experience and interaction design
Build user journeys, workflows, information architecture, interaction model, visual language, accessibility behaviors, prototypes and error/degraded states. For JARVIS itself, preserve voice-first interaction, locked visibility modes, separate adaptive presentation forms, Idea Workspace, and City-as-projection decisions.

## 5. Architecture and engineering design
Produce system context, component/service boundaries, data flows, identity and permission model, API/event contracts, storage, runtime topology, provider strategy, observability, deployment profile, failure modes, threat model, resource envelope and ADRs. Candidate technologies remain unselected until evaluated and approved.

## 6. Planning and work-package preparation
Decompose the accepted design into bounded work packages with objective, rationale, exact scope/files, exclusions, dependencies, agent roles, tool allowlists, data classes, permission ceiling, resource/cost budget, test plan, acceptance evidence, rollback, stop conditions and owner. Validate dependency cycles and resource conflicts.

## 7. Explicit approval gates
The user may approve design, approve creation of work packages, approve implementation of a specific package, approve release, or approve external publication/deployment. These are separate decisions. Approval is bound to a proposal version and scope. Material changes require renewed approval. Agent consensus never substitutes for the user.

## 8. Build and integration
Use isolated branches/workspaces, bounded workers, deterministic mocks and reviewable commits. Preserve existing user changes. Use adapters for external systems. Capture source diffs, dependency/license changes, build outputs and provenance. Do not install dependencies, provision services or alter the host outside approved scope.

## 9. Verification and quality
Run unit, contract, integration, end-to-end, security, privacy, performance, accessibility, compatibility, backup/restore and rollback tests as applicable. Keep failed, skipped, blocked and unverified results distinct. Independent reviewer examines high-impact work. A demo is not release evidence.

## 10. Release candidate and operations
Prepare reproducible build, checksums, software bill of materials, licenses, release notes, configuration/migration plan, support model, observability, incident plan, backup/restore, rollback and known limitations. Release/publish/deploy requires explicit approval and a valid policy gate.

## 11. Product lifecycle
Proposed → Discovery → Defined → Designed → Approved → In Development → Verification → Release Candidate → Approved Release → Operated → Maintained → Deprecated/Archived. A product may be paused, rejected or pivoted at any stage. Preserve history and user assets.

## 12. Roles and interfaces
Product strategist, requirements analyst, architect, designer, engineers, domain specialists, QA, security reviewer, release manager and product owner are role profiles. JARVIS orchestrates; the user remains owner. Product Factory consumes Idea Workspace snapshots and emits project/mission proposals to the Mission Engine. Creation District executes only approved work packages.

## 13. Resource and cost accounting
Track CPU/RAM, storage, network, provider requests/tokens, agent time, build/test time, external monetary cost and human review. Compare options and no-build alternatives. No paid service, cloud deployment, advertising, domain purchase, company registration, hiring, contract or external outreach without explicit approval.

## 14. Acceptance
A product handoff is complete only when requirements trace to artifacts/tests, build is reproducible, provenance/licenses are recorded, security/accessibility/performance are reviewed, rollback and recovery are defined, known limitations are explicit, and the user accepts the deliverable. Distinguish prototype, beta, release candidate and production.
