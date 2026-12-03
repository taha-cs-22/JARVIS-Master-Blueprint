# JARVIS Infrastructure, Deployment & Resource Architecture
**Document ID:** JAR-INF-MASTER-001  
**Status:** Design baseline — implementation not authorized  
**Version:** 1.0  
**Date:** 2026-12-01

## 1. Purpose
This document defines the infrastructure foundation on which JARVIS Intelligence, Civilization OS, Operations, Experience, and Governance run. It translates the approved product and architecture principles into deployable boundaries, resource contracts, lifecycle rules, and measurable acceptance criteria. It is a design specification, not a deployment instruction.

## 2. Scope
In scope: device/runtime topology; local and hybrid compute; model and agent workers; storage; networking; Windows startup and background execution; rendering budgets; installation and updates; monitoring; scaling; recovery; resource/cost accounting. Out of scope: selecting a final vendor or engine without evidence, granting operational permissions, changing the user's machine, or authorizing implementation.

## 3. Authority and decision status
The following are approved product constraints:
- **INF-PR-001:** JARVIS is voice-first; the local wake-word path remains available without requiring a cloud round trip.
- **INF-PR-002:** runtime and desktop presentation are separate lifecycle domains. Closing or hiding the UI must not terminate permitted background runtime work.
- **INF-PR-003:** default autonomy is Suggest. Research, analysis, simulation, and proposals may be proactive within policy; consequential execution requires explicit authorization.
- **INF-PR-004:** hybrid local/cloud capability is required, with data classification and policy governing every egress path.
- **INF-PR-005:** the three visual modes are locked: Immersive, Compact, Hidden. Hidden mode means no visible UI, not stopped runtime.
- **INF-PR-006:** the Civilization workspace is a projection of operational truth, not an independent execution engine.
- **INF-PR-007:** adaptive quality, LOD, streaming, bounded queues, background throttling, and graceful degradation are mandatory design strategies.
- **INF-PR-008:** user approval of this design does not authorize implementation or operation.

Implementation choices remain **TBD** pending benchmarks and threat review: 3D engine/renderer; STT/TTS; database and vector store; queue/event-bus implementation; model providers and routing; worker isolation mechanism; Windows service manager; installer/updater; telemetry stack.

## 4. System topology
The infrastructure is divided into independently supervised planes:

| Plane | ID | Responsibility | Must not become |
|---|---|---|---|
| Control plane | INF-CPL-01 | lifecycle, policy checks, scheduling, health, configuration | a bypass around approval |
| Intelligence plane | INF-IPL-01 | intent, context, reasoning, planning, memory mediation | direct unrestricted OS access |
| Execution plane | INF-EXE-01 | isolated workers, tools, mission steps | a self-authorizing agent |
| Data plane | INF-DAT-01 | durable records, indexes, event persistence | an ungoverned data lake |
| Experience plane | INF-EXP-01 | voice, Energy Core, desktop, city visualization | source of operational truth |
| Integration plane | INF-INT-01 | provider/API/device/world gateways | a trusted implicit boundary |
| Assurance plane | INF-ASR-01 | audit, observability, backup, evaluation | optional afterthought |

Every cross-plane call MUST carry a trace ID, caller identity, capability context, data classification, deadline, and policy decision reference where applicable.

## 5. Reference deployment topology
The initial target is a single-user Windows desktop deployment with optional approved cloud services. Components are logically isolated even if several share one process initially. Process separation MUST be introduced where it materially reduces privilege, crash, privacy, or resource coupling.

**Local core:** wake-word listener, session manager, policy/approval client, local event journal, resource monitor, configuration, and local model/voice adapters where selected.

**Optional local services:** database, vector index, model runtime, worker pool, renderer, cache, and local speech services. Each is independently startable and degradable.

**Optional cloud services:** hosted model endpoints, speech services, remote research connectors, backup destinations, and approved synchronization. Cloud availability is never assumed for local wake-word detection, policy enforcement, or access to local-only data.

## 6. Normative architecture requirements
- **INF-REQ-001 MUST:** the runtime MUST start and recover independently of the desktop window.
- **INF-REQ-002 MUST:** each component MUST declare CPU, RAM, storage, network, and GPU budgets, including idle and peak envelopes.
- **INF-REQ-003 MUST:** all queues MUST be bounded and define overflow behavior.
- **INF-REQ-004 MUST:** each worker MUST have a declared capability set, resource ceiling, deadline, and cancellation contract.
- **INF-REQ-005 MUST:** all external egress MUST pass through a policy-aware gateway.
- **INF-REQ-006 MUST:** no cloud fallback may silently transmit data classified local-only or restricted.
- **INF-REQ-007 MUST:** UI failure MUST NOT corrupt mission state or bypass approval.
- **INF-REQ-008 MUST:** the system MUST expose degraded, unavailable, stale, and unknown states distinctly.
- **INF-REQ-009 SHOULD:** expensive services SHOULD be demand-started and stopped after an idle grace period.
- **INF-REQ-010 SHOULD:** compute scheduling SHOULD prioritize interactive voice and safety/control tasks over background exploration.
- **INF-REQ-011 MAY:** optional workloads MAY be offloaded to cloud when policy, user configuration, connectivity, and cost limits allow.

## 7. Component contracts
Every infrastructure component publishes:
1. Component ID and version.
2. Owner plane and trust zone.
3. Startup dependencies and health checks.
4. Resource envelope and concurrency limits.
5. Input/output schema versions.
6. Authentication and capability requirements.
7. Data classes accepted and emitted.
8. Timeout, retry, cancellation, and idempotency behavior.
9. Audit events and metrics.
10. Failure mode and fallback mode.

The service registry MUST reject components lacking a valid contract or mark them `Unverified` and prevent production scheduling.

## 8. Lifecycle model
Infrastructure component states: `Declared → Validating → Starting → Ready → Degraded → Draining → Stopped`; terminal or exceptional states include `Failed`, `Quarantined`, and `Retired`.

A component may enter `Ready` only after dependency checks, configuration validation, capability registration, resource admission, and health verification. `Degraded` MUST publish which functions remain available. `Draining` MUST stop accepting new work and finish or safely checkpoint active work according to its contract.

## 9. Failure and degradation strategy
- Cloud outage: continue local wake word, local policy, local journal, and eligible local workflows; mark cloud-dependent features unavailable.
- Model provider outage: route only to an eligible alternative; otherwise explain the limitation rather than changing privacy class.
- Storage pressure: stop cache growth, reject nonessential writes, preserve audit and mission integrity, alert before critical thresholds.
- Renderer crash: restart the presentation process; runtime and mission execution remain governed independently.
- Worker crash: mark the task attempt failed, preserve trace/audit, retry only if idempotent and within budget.
- Resource pressure: throttle background agents, lower city LOD, pause noncritical simulations, then reject new optional work.

## 10. Security, privacy, and governance
Infrastructure inherits the Security & Governance Architecture. No component may mint its own approval, broaden its capability, or change data classification. Secrets are injected at runtime from an approved secret store or protected OS mechanism; they MUST NOT be written into logs, manifests, prompts, or diagnostic bundles. Local/cloud routing MUST be explainable and auditable.

## 11. Observability
Required common fields: `timestamp_utc`, `component_id`, `component_version`, `trace_id`, `session_id` when applicable, `mission_id` when applicable, `worker_id`, `resource_profile`, `state`, `policy_decision_id`, `data_class`, `error_code`, `duration_ms`.

Metrics include startup duration, readiness, crash/restart counts, queue depth, queue age, CPU/RAM/GPU, disk free space, network latency, provider latency, token/cost usage, cache hit rate, and degraded time. Logs MUST be structured and redact secrets and sensitive payloads.

## 12. Dependencies
Depends on Phase 1 product requirements; Phase 2 civilization registry and city map; Phase 3 lifecycle/orchestration; Phase 4 technical/data contracts; Phase 5 security, policy, approval, audit, privacy, backup, and incident response.

## 13. Acceptance criteria
- **INF-ACC-001:** a reference topology identifies every plane, trust boundary, and permitted interface.
- **INF-ACC-002:** all services have resource envelopes and bounded queues.
- **INF-ACC-003:** closing the UI does not stop runtime or alter authorization.
- **INF-ACC-004:** cloud outage and provider outage produce documented degraded behavior.
- **INF-ACC-005:** local-only data cannot reach cloud through fallback.
- **INF-ACC-006:** resource pressure causes deterministic throttling rather than uncontrolled exhaustion.
- **INF-ACC-007:** audit and mission state survive renderer and worker failures.
- **INF-ACC-008:** all implementation choices marked TBD have benchmark plans.

## 14. Open decisions
No final technology selection is made here. Selection records must include candidate set, reproducible benchmark, hardware profile, privacy/security review, maintenance outlook, failure behavior, and exit strategy. A benchmark winner is not automatically approved for deployment; implementation authorization remains a separate gate.

## 15. Traceability
`INF-REQ-*` maps to product principles `INF-PR-*`, Security requirements `SEC-*`, orchestration requirements `MIS-*`, data requirements `DAT-*`, and experience requirements `EXP-*`. The final traceability matrix is maintained in `14_INFRASTRUCTURE_DECISIONS_AND_TRACEABILITY.md`.
