# Agent Workforce and Organization

**Status:** APPROVED DESIGN  
**Provenance:** Newly authored architecture specification.  
**Implementation authorization:** None.

## Organization model
JARVIS is the chief orchestrator. Specialist agents are organized by domain, mission, and capability, with optional district directors coordinating work. Organization charts are descriptive; they do not create authority.

## Agent descriptor
Each agent has stable ID and version; name; role; skills; domain expertise; allowed task classes; model profile; knowledge sources; memory scope; tool allowlist; permission ceiling; resource budget; concurrency limit; timeout/retry policy; evidence obligations; output schema; audit identity; health; performance; lifecycle.

## Delegation
1. User approves a bounded mission.
2. Orchestrator decomposes it into work packages with dependencies and acceptance criteria.
3. Each work package receives a narrow scope and least-privilege agent/tool set.
4. Control plane checks policy, approval, budget, data classification, and target scope.
5. Agents produce structured outputs and evidence.
6. Independent evaluation/review checks correctness and completeness.
7. Orchestrator reports actual outcomes, partial failures, and remaining decisions.

Agent consensus is advisory only. Agents cannot delegate broader authority than they received, self-approve, change policy, or silently create new agents with privileges.

## Team patterns
Research team; engineering team; design team; security review team; simulation team; quality/evaluation team; operations/reliability team. A team is a temporary workflow composition, not a new authority domain.

## Failure handling
Bounded retries, per-agent budgets, cancellation, checkpoints, deterministic handoff contracts, duplicate-work detection, and escalation when evidence conflicts. On uncertain execution state, reconcile before retry.

## Performance
Evaluate task success, evidence quality, calibration, latency, cost, tool reliability, policy adherence, rework, and human review outcomes. Avoid optimizing for token volume or agent count.
