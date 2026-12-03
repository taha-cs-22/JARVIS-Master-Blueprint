# Logical API Operations and Event Catalog

**Status:** APPROVED DESIGN baseline. **Transport selection:** Not locked. **Implementation authorization:** None.

## 1. Contract posture
The following are logical operations, not a commitment to REST, WebSocket, named pipes, gRPC or any specific transport. The local runtime owns the API surface. All calls carry authenticated principal, session, scope, correlation ID, schema version and deadline. Localhost/local IPC is still a security boundary.

## 2. Query operations
| Operation | Purpose | Required scope |
|---|---|---|
| runtime.get_health | Runtime readiness/degradation | Runtime status |
| runtime.get_capabilities | Advertised runtime features | User-visible capability list |
| session.get / session.list | Read session state | Own principal/session |
| conversation.get_state | Current turn/context summary | Session scope |
| mission.get / mission.list | Mission read model | Project/mission scope |
| work_package.get / list | Delegated work state | Mission scope |
| approval.get / list | Approval requests and outcomes | Approver/requester visibility policy |
| agent.get / list | Agent registry and assignments | Workforce visibility scope |
| tool.get / list | Tool descriptors and lifecycle | Tool catalog scope |
| capability.get / list | Capability registry | Capability visibility |
| memory.search | Scoped memory retrieval | Memory bank and sensitivity |
| knowledge.query | Graph/entity retrieval | Entity-level access filters |
| evidence.get | Evidence metadata/content pointer | Evidence scope and classification |
| city.get_projection | City/district/building read model | User's city visibility |
| resource.get_usage | Resource measurements | Principal/mission scope |
| device.list | Enrolled device state | Principal-owned devices |
| notification.list | User notifications | Principal |
| simulation.get | Branch-bound simulation results | Project/branch scope |

## 3. Command operations
| Operation | Effect | Required gate |
|---|---|---|
| conversation.submit_turn | Starts model turn | Session and provider/data policy |
| conversation.cancel_turn | Cancels generation | Session ownership |
| mission.propose | Creates draft proposal | User/session identity |
| mission.approve | Approves exact mission | Human approval service |
| work_package.create | Creates bounded work | Approved mission scope |
| work_package.cancel | Stops queued/running work | Owner/authorized operator |
| tool.invoke | Requests tool execution | Registry, policy, approval, budget, action gate |
| approval.decide | Approve/deny exact request | Trusted human principal and separation of duties |
| memory.remember | Stores scoped memory | Data policy, retention and provenance |
| memory.correct / forget | Corrects or removes memory | Data sovereignty workflow |
| device.enroll / revoke | Changes device trust | Protected identity workflow |
| connector.grant / revoke | Changes external data access | Explicit consent and scope |
| data.export / delete | User data rights request | Identity, policy, approval and retention |
| simulation.run | Runs isolated scenario | Branch, budget and safe execution policy |
| capability.propose_change | Proposes lifecycle/architecture change | Review; activation separately approved |

## 4. Event catalog
All events are versioned and idempotent by event ID. Consumers record sequence/cursor and do not repeat external side effects on replay.

**Runtime/session:** RuntimeStarted, RuntimeReady, RuntimeDegraded, RuntimeStopped, SessionCreated, SessionResumed, SessionEnded.

**Conversation/voice:** WakeDetected, AudioCaptureStarted, TranscriptProduced, TranscriptUncertain, TurnStarted, TurnInterrupted, TurnCompleted, TTSStarted, TTSCompleted, AudioDeviceChanged.

**Mission/workforce:** MissionProposed, MissionApproved, WorkPackageCreated, WorkPackageQueued, AgentAssigned, WorkStarted, WorkBlocked, ApprovalRequested, WorkCancelled, WorkVerified, WorkCompleted, WorkFailed.

**Governance/security:** PolicyDecisionRecorded, ApprovalGranted, ApprovalDenied, ApprovalExpired, ApprovalRevoked, ToolInvocationDenied, DeviceEnrolled, DeviceRevoked, ConnectorGrantCreated, ConnectorGrantRevoked, IncidentOpened, IncidentUpdated, IncidentClosed.

**Data/knowledge:** MemoryCreated, MemoryCorrected, MemoryDeleted, EvidenceCaptured, EvidenceIntegrityFailed, ClaimAssessed, KnowledgeEntityLinked, ExportRequested, ExportCompleted, RetentionJobCompleted.

**City/capability:** CapabilityProposed, CapabilityReviewed, CapabilityActivated, CapabilityDegraded, CapabilityRetired, BuildingRegistered, BuildingStateChanged, CityProjectionStale.

**Resources/simulation:** BudgetReserved, BudgetReleased, ResourceThresholdReached, ProviderUnavailable, SimulationStarted, SimulationCompleted, SimulationFailed, BranchCreated, MergeProposed.

## 5. Event payload rules
Common envelope: event_id, event_type, schema_version, occurred_at, recorded_at, producer_id, principal_id, scope_id, correlation_id, causation_id, sequence, sensitivity, provenance_ref, payload. No secrets in event payloads. Large artifacts are references with hashes.

## 6. Error and retry semantics
Use the normalized API error schema. Retry only transient, idempotent operations with bounded backoff. A timeout on an external side effect requires reconciliation before retry. Missing identity, policy, approval, scope or audit denies restricted operations.

## 7. Versioning and compatibility
Each operation and event declares request/response or payload schema version. Breaking changes require major version and migration. Unknown event types may be stored/quarantined but cannot trigger commands. Consumers must tolerate duplicate delivery and handle stale cursors.

## 8. Acceptance
Contract tests cover valid/invalid schema, scope denial, expired approval, duplicate/reordered events, replay, timeout, cancellation, provider outage, event version mismatch, and audit failure.
