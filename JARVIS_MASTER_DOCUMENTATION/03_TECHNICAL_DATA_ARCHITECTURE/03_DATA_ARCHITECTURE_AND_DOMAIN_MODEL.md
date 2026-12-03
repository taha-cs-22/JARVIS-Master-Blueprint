# Data Architecture & Canonical Domain Model

**Document ID:** JVC-TA-003  
**Status:** Design specification

## 1. Purpose

Define the canonical information model behind JARVIS. The same Mission viewed in a dashboard, city building, agent workspace or audit timeline must remain the same Mission, not four independently editable copies.

## 2. Data principles

- One authoritative owner per aggregate.
- Stable identifiers independent of display names and physical storage.
- Explicit versioning and timestamps.
- Provenance for externally sourced or model-derived information.
- Classification and access policy attached to data.
- Soft deletion or tombstones where history and audit require preservation.
- Projections are rebuildable and identify their source version.
- Data minimization and retention are designed at creation time.

## 3. Canonical entity families

### 3.1 Identity
`Principal`, `UserProfile`, `AgentIdentity`, `ServiceIdentity`, `DeviceIdentity`, `Session`, `CredentialReference`.

### 3.2 Work and execution
`Mission`, `Task`, `WorkflowDefinition`, `WorkflowRun`, `ExecutionAttempt`, `ToolInvocation`, `ApprovalRequest`, `Plan`, `Dependency`, `DeliveryPackage`, `VerificationResult`.

### 3.3 Knowledge and memory
`Source`, `EvidenceItem`, `Claim`, `KnowledgeEntity`, `KnowledgeRelation`, `MemoryRecord`, `Experience`, `Lesson`, `EmbeddingReference`, `RetrievalTrace`.

### 3.4 Civilization
`World`, `District`, `Neighborhood`, `Building`, `Facility`, `Floor`, `Room`, `ServiceNode`, `PopulationMember`, `TransitRoute`, `WorldGate`, `CivilizationEvent`.

### 3.5 Resources and governance
`ResourceBudget`, `ResourceReservation`, `Policy`, `PolicyDecision`, `Approval`, `AuditEvent`, `DataClassification`, `RetentionRule`, `RiskRecord`.

### 3.6 Experience
`ConversationSession`, `Turn`, `AudioSession`, `PresentationRequest`, `ViewState`, `Notification`, `UserPreference`.

## 4. Universal entity envelope

Every durable domain entity SHOULD expose:
- `id`: immutable opaque identifier;
- `entity_type`;
- `schema_version`;
- `created_at`, `updated_at`;
- `created_by` and `owner_domain`;
- `lifecycle_state`;
- `revision` or concurrency token;
- `classification`;
- `provenance_ref` where relevant;
- `correlation_id` for originating activity;
- `deleted_at`/tombstone state where applicable.

Not every field belongs physically in every table; the contract must nevertheless make the information available where required.

## 5. Mission aggregate example

A Mission is the durable representation of a goal. It contains:
- mission identity and human-readable title;
- goal and success criteria;
- scope and explicit exclusions;
- constraints and assumptions;
- requester and responsible orchestrator;
- assigned agents and required capabilities;
- task graph and dependency edges;
- budget and reservation references;
- policy and approval references;
- status and status history;
- evidence, artifacts and verification results;
- delivery receipt;
- evaluation and lessons references.

The Mission Service is the write authority. Dashboards and Civilization OS display projections.

## 6. Relationships and cardinality

- A Mission has one requester and one accountable orchestrator.
- A Mission has one or more Tasks when decomposed; a simple mission may contain one task.
- A Task may have multiple execution attempts, but only one active attempt per concurrency key unless policy allows otherwise.
- An Agent may participate in many missions, but each invocation is scoped to a mission/task.
- An Approval is bound to a specific action scope and expires; it is not a reusable blanket token.
- A DeliveryPackage references immutable artifact versions and verification evidence.
- A Building may host many service nodes, but its visual existence does not imply that every hosted service is operational.
- A MemoryRecord may reference multiple source experiences; retrieval must retain provenance.

## 7. State and consistency

Use aggregate revisions or equivalent optimistic concurrency controls to prevent lost updates. Commands include an expected revision where concurrent changes matter. A stale write is rejected with a conflict result and current revision metadata.

Cross-domain consistency is generally eventual through events and projections. The UI must show freshness and pending synchronization. Security-critical decisions are evaluated against authoritative current policy, not an eventually consistent display projection.

## 8. Time model

Store canonical timestamps in UTC with explicit source timezone where local interpretation matters. Preserve:
- event occurrence time;
- ingestion/recording time;
- processing time;
- user-visible local time;
- source-provided time and confidence.

Clock skew must be considered for distributed workers. Event ordering should rely on aggregate sequence/version where possible, not wall-clock timestamps alone.

## 9. Data classification

Proposed classification levels:
- **Public:** intentionally shareable information.
- **Internal:** ordinary private application information.
- **Confidential:** project, business or personal content with restricted access.
- **Restricted:** credentials, security-sensitive material or highly sensitive records.

Classification is a design framework, not a claim that all legal categories have been finalized. Policy must define allowed processing locations, model eligibility, logging restrictions and retention.

## 10. Data lifecycle

`Created → Validated → Active → Superseded/Archived → Retention Review → Deleted or Preserved`

Deletion may be constrained by audit obligations, user requests, legal requirements or linked records. The system must distinguish removal from active indexes, archival, cryptographic erasure and immutable audit retention. Exact retention schedules remain TBD.

## 11. Integrity and migration

- Validate schema on ingress.
- Use transactional writes within an aggregate boundary.
- Record migrations with version, checksum, start/end and outcome.
- Back up before destructive migrations.
- Support dry-run and compatibility checks.
- Preserve original source content when transformation is material to provenance.
- Never silently drop unknown fields during a downgrade.

## 12. Acceptance criteria

- Every core entity has a stable ID and owning service.
- A Mission is identical across all views.
- Stale writes are detected.
- Sensitive data classification influences retrieval and provider routing.
- Source lineage survives indexing and summarization.
- Migrations can be tested, backed up and reconciled.
