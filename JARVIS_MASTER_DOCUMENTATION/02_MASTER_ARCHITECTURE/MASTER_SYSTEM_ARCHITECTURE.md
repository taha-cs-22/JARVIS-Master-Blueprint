# Master System Architecture

**Status:** APPROVED DESIGN — target architecture  
**Provenance:** Newly authored cumulative architecture synthesis.  
**Implementation authorization:** None.

## Logical domains
1. **Intelligence:** conversation, planning, reasoning, model routing, specialist capabilities.
2. **Civilization:** registry, city/district/building lifecycle, relationships, resources, history, projections.
3. **Operations:** missions, workflows, task graphs, agent orchestration, execution and recovery.
4. **Experience:** voice, presence, desktop UI, Idea Workspace, city visualization, device continuity.
5. **Governance:** identity, trust, policy, authorization, approvals, audit, data sovereignty, risk.
6. **Infrastructure:** runtime, providers, tools, storage, events, resource scheduling, observability.

These are ownership boundaries, not a mandate for six processes or microservices.

## Planes and trust boundaries
- Experience plane receives human input and renders state; it cannot grant authority.
- Intelligence plane interprets, reasons, plans, proposes; model output is untrusted.
- Control plane validates identity, policy, scope, approval, budgets, and action contracts; it is authoritative.
- Execution plane performs only admitted actions.
- Data plane stores authoritative records, derived indexes, memory, artifacts, and evidence with access labels.
- Observability plane records health/performance/events without leaking secrets.

No LLM, agent, city object, simulation, memory system, or consensus may grant permissions.

## Shared services
Identity & Device Trust; Policy/Authorization; Human Approval/Consent; Mission/Workflow Engine; Event Bus/Session Manager; Agent/Capability Registry; Tool/Connector Registry; Model Gateway; Knowledge Graph/Evidence Index; Memory Service/Adapters; Artifact/Version Store; Resource Scheduler/Budget Manager; Audit Ledger/Provenance; Observability/Diagnostics/Notifications; Backup/Recovery; Evaluation; Capability Lifecycle.

Each service has one authoritative owner and documented read/write contracts.

## Request lifecycle
Capture input → resolve identity/language/intent/sensitivity → retrieve authorized context → clarify ambiguity → produce evidence-backed proposal with assumptions/options/risks/resources → collaborate in Idea Workspace where useful → obtain scoped approval → decompose into missions/work packages → schedule bounded agents/tools through control plane → record outputs/evidence/resource usage → evaluate acceptance → retain permitted learning/update projections.

## Universal agent contract
Stable identity; role; skills; task classes; knowledge sources; memory scopes; tool allowlist; permission ceiling; model profile; resource budget; timeout/retry policy; output schema; evidence obligations; audit identity; lifecycle/version; health/performance metrics. Delegated authority is narrower than approved scope and expires with the task.

## Reliability
Use bounded retries, idempotency, checkpoints, cancellation, resumable workflows, explicit partial states, and compensation only where safe. Timeout is not proof of failure; reconcile actual state before retrying. Fail closed on missing authorization, ambiguous scope, stale approval, integrity failure, or unavailable audit.

## Resource awareness
Track CPU, RAM, storage, network, API requests, tokens, agent time, energy, external cost, and human attention. Adapt concurrency/context/indexing/effects to available resources. Do not assume a discrete NVIDIA GPU or high-memory host.

## Invariants
One authoritative control plane; no self-approval; no visual projection as source of truth; no hidden data egress; no fabricated telemetry; no cross-device context without trust/consent; no unreviewed infrastructure selection; consequential outputs trace to task, source, decision, and approval.
