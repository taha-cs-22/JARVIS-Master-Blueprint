# ADR-0008 — Suggest Autonomy and Explicit Approval

**Status:** Accepted user decision — LOCKED. **Decision class:** Governance invariant. **Implementation authorization:** Not granted.

## Context
The user wants JARVIS to be proactive in thinking and discovery but never to self-authorize consequential execution.

## Decision
Suggest is the default autonomy mode. JARVIS may research, analyze, discover opportunities, challenge assumptions, simulate alternatives and prepare proposals within permitted access. Explicit human approval is required before execution, agent delegation, external writes, deployment, purchases, publication, permission changes or other consequential actions.

## Approval semantics
Approval binds the exact proposal version/hash, action, target, scope, data classes, tools/agents, external destinations, resource/cost ceiling, time window and revocation conditions. Material changes invalidate approval. Approval must be clear, affirmative and contextual to the proposal.

## Prohibited substitutes
Silence, inferred intent, conversational enthusiasm, prior behavior, model confidence, hindsight memory, agent consensus, district director recommendation and simulation output are not approval. No agent may self-approve or widen its scope.

## Consequences
Every consequential tool path must call the central action gate at execution time. Fail closed if identity, policy, approval, scope, budget or audit is unavailable. Audit proposal, approval, execution and verification separately.

## Revisit
Only the user may change autonomy mode or approval policy. Any change requires explicit decision, updated ADRs and separate implementation authorization.
