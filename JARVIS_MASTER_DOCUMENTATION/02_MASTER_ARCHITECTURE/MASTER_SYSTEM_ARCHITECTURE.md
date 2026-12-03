# Master System Architecture

**Status:** APPROVED DESIGN; target architecture. **Implementation authorization:** None.

## Six logical domains
Intelligence (conversation, reasoning, models); Civilization (city registry/lifecycle); Operations (missions/workflows/agents); Experience (voice/UI/Idea Workspace/devices); Governance (identity, policy, approval, audit, sovereignty); Infrastructure (runtime, providers, tools, storage, resources, observability). These are ownership boundaries, not necessarily separate processes.

## Planes
Experience receives input/renders state. Intelligence reasons and proposes. Control validates identity, policy, scope, approval, budget, and action contracts. Execution performs only admitted actions. Data stores authoritative records and derived indexes with access labels. Observability records health/events without leaking secrets. Control plane is authoritative: models, agents, memory, city projections, simulations, and consensus cannot grant permissions.

## Shared services
Identity/device trust; policy/authorization; approval/consent; mission/workflow engine; event bus/session manager; agent/capability registry; tool/connector registry; model gateway; knowledge graph/evidence index; memory adapters; artifact/version store; resource scheduler; audit/provenance; observability; backup/recovery; evaluation; lifecycle.

## Request lifecycle
Capture → resolve identity/language/intent/sensitivity → retrieve authorized context → clarify → evidence-backed proposal → collaborative workspace → scoped approval → decompose missions → schedule bounded agents → record outputs/evidence/resources → evaluate → retain permitted learning.

## Agent contract
Stable identity, role, skills, task classes, knowledge sources, memory scope, tool allowlist, permission ceiling, model profile, budget, timeout/retry, output schema, evidence obligations, audit identity, lifecycle/version, health/performance.

## Reliability and resources
Use bounded retries, idempotency, checkpoints, cancellation, resumable state, and reconciliation before retry. Fail closed on missing approval/policy/audit/scope. Track CPU/RAM/storage/network/API/tokens/agent time/energy/cost/attention. Degrade concurrency, context, indexing, and effects under resource pressure.

## Invariants
No self-approval; no hidden data egress; no fabricated telemetry; no untrusted cross-device continuity; no unreviewed dependencies; every consequential output traces to task, evidence, decision, and approval.
