# Agent Workforce and Organization

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

JARVIS is chief orchestrator. Specialist agents and district directors coordinate within delegated authority; organization charts do not create permissions.

Agent descriptor: stable ID/version, role, skills, task classes, model profile, knowledge sources, memory scope, tool allowlist, permission ceiling, resource budget, concurrency, timeout/retry, output schema, evidence obligations, audit identity, lifecycle, health, performance.

Delegation: user approves bounded mission → orchestrator decomposes dependency-aware work packages → each gets narrow agent/tool scope → control plane validates approval/policy/data/budget → agents produce structured outputs/evidence → independent evaluation → report verified and unresolved outcomes.

Agent consensus is advisory. Agents cannot self-approve, widen scope, alter policy, or create privileged agents. Evaluate task success, evidence quality, calibration, latency, cost, reliability, policy adherence, rework, and human review—not token volume or agent count.
