# Agent, Mission and Workflow Contracts

**Status:** APPROVED DESIGN. **Provenance:** Newly authored. **Implementation authorization:** None.

## Agent request
agent_id/version, mission_id, work_package_id, objective, allowed inputs, output schema, tool allowlist, permission ceiling, data scope, resource/time budget, evidence requirements, stop conditions, approval reference, correlation ID.

## Agent response
status, structured result, artifacts, evidence references, assumptions, confidence, tool activity, resource use, warnings, unresolved questions, and audit correlation. Free-form narrative alone is insufficient for critical workflows.

## Workflow graph
Nodes are work packages; edges encode dependency, data/artifact handoff, and completion conditions. Detect cycles, missing inputs, impossible deadlines, resource overcommit, and privilege escalation before dispatch.

## Enforcement
Orchestrator cannot exceed approved mission scope. Agents receive least privilege and task-scoped credentials. Each tool action is independently checked by the action gate. Cancellation and revocation propagate to workers. Partial work is retained with explicit state.

## Evaluation
Use independent validation for high-impact outputs, evidence coverage, schema validation, acceptance criteria, policy adherence, and reproducibility.
