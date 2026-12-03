# Service Boundaries & Component Catalog

**Document ID:** JVC-TA-002  
**Status:** Design specification

## 1. Purpose

Define ownership boundaries for the logical services of JARVIS. The city metaphor may show services as buildings, but a building is not necessarily a process, deployment unit or database. Spatial organization must not dictate technical coupling.

## 2. Boundary rules

A service boundary is justified by one or more of:
- distinct authority or trust boundary;
- independent lifecycle or failure domain;
- different resource profile;
- stable domain ownership;
- separate scaling or deployment need;
- replaceable external integration.

Do not create a service solely to match every visual building. Closely related capabilities may share a process while retaining separate interfaces.

## 3. Core service catalog

| ID | Service | Owns | Key interfaces |
|---|---|---|---|
| SVC-IDN | Identity Service | User, agent, device and service principals | ResolvePrincipal, AuthenticateSession |
| SVC-POL | Policy Engine | Policy evaluation and capability decisions | EvaluatePolicy |
| SVC-APR | Approval Engine | Approval requests, scope, expiry and decision | RequestApproval, ResolveApproval |
| SVC-AUD | Audit Ledger | Append-only action and decision records | AppendAudit, QueryAudit |
| SVC-INT | Intent Service | Parsed user intent and ambiguity state | InterpretIntent |
| SVC-CTX | Context Service | Session and task context assembly | BuildContext |
| SVC-REA | Reasoning Service | Candidate analyses and structured conclusions | ProduceAnalysis |
| SVC-PLN | Planning Service | Plans, dependencies and estimates | CreatePlan, ValidatePlan |
| SVC-MIS | Mission Service | Mission/task lifecycle and assignments | CreateMission, TransitionMission |
| SVC-AGT | Agent Registry & Runtime | Agent definitions, invocation and state | ResolveAgent, InvokeAgent |
| SVC-SKL | Skill Registry | Skill contracts, versions and tests | ResolveSkill |
| SVC-WFL | Workflow Service | Durable workflow definitions and runs | StartWorkflow, ResumeWorkflow |
| SVC-TOL | Tool Registry & Broker | Tool metadata and governed invocation | DiscoverTool, InvokeTool |
| SVC-MDL | Model Gateway | Provider abstraction, routing and usage | Generate, Embed, Stream |
| SVC-KNW | Knowledge Service | Sources, evidence, indexing and retrieval | IngestSource, RetrieveEvidence |
| SVC-MEM | Memory Service | Episodic/semantic memory and Hindsight adapter | RecordExperience, Recall |
| SVC-PRJ | Project Service | Project workspaces and artifacts | GetProject, LinkArtifact |
| SVC-CIV | Civilization OS | District, building and world state | GetEntity, UpdateProjection |
| SVC-EVT | Event Service | Event publication, subscription and replay | Publish, Subscribe |
| SVC-RSC | Resource Scheduler | Budgets, quotas and job admission | Estimate, Reserve, Release |
| SVC-EVL | Evaluation Service | Quality, safety and outcome evaluation | EvaluateResult |
| SVC-OBS | Observability Service | Metrics, traces, health and diagnostics | ReportHealth, QueryTelemetry |
| SVC-DEL | Delivery Service | Verified output packages and handoff | PrepareDelivery, AcknowledgeReceipt |
| SVC-VIS | Visual Presentation Service | View resolution and presentation models | ResolveView, ComposeViews |

## 4. Ownership and forbidden coupling

- UI MUST NOT write directly to mission, approval or audit tables.
- Model Gateway MUST NOT decide whether an action is authorized.
- Memory Service MUST NOT write policy grants or approval outcomes.
- Agent Runtime MUST NOT invoke arbitrary tools outside Tool Broker.
- Civilization OS MUST NOT create shadow mission state; it projects operational entities.
- Observability MUST NOT become a second source of truth for business state.
- Resource Scheduler MUST NOT change the scope of an approval.
- Evaluation may recommend remediation but cannot deploy it.

## 5. Interface pattern

Each service exposes:
1. command interface for state-changing requests;
2. query interface for read models;
3. event contract for material state changes;
4. health/capability endpoint;
5. schema/version metadata;
6. authorization requirements.

A command response should include accepted/rejected status, entity ID, resulting version, correlation ID and structured reason. Asynchronous commands return an operation reference, not a false claim of completion.

## 6. Data ownership

Each domain declares its authoritative write owner. Other domains consume events or query APIs and maintain rebuildable projections. Cross-domain transactions should be avoided; use durable workflows, idempotent commands and compensating actions where appropriate.

## 7. Evolution and versioning

- Additive fields are preferred.
- Breaking changes require a new contract version and migration plan.
- Consumers must reject unsupported major versions.
- Deprecation requires a compatibility window and usage telemetry.
- Schema changes require fixtures, migration tests and rollback strategy.
- No silent reinterpretation of existing records.

## 8. Deployment profiles

**Profile A — Constrained local:** consolidated runtime process, local stores, low concurrency, hosted model optional.

**Profile B — Expanded local:** separate worker/voice/renderer processes, stronger local models and dedicated database where justified.

**Profile C — Hybrid distributed:** local control plane with optional remote workers/providers; every remote execution crosses explicit trust, identity, policy and audit boundaries.

**Profile D — Future multi-node:** independent services and replicated infrastructure only after operational need and security design.

## 9. Acceptance criteria

- Every stateful entity has one authoritative owner.
- UI and agents cannot bypass service contracts.
- Each service can report health and capability state.
- A service can be replaced without rewriting unrelated domains.
- Contract tests detect incompatible changes.
- Logical service boundaries remain intact even in a consolidated deployment.
