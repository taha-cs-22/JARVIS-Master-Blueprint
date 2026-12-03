# ADR-0004 — JARVIS City as Runtime Projection

**Status:** ACCEPTED USER DECISION. **Implementation authorization:** None.

## Decision
"Show work" opens JARVIS City rather than a generic command center. City visualizes runtime entities, agents, missions, capabilities, resources, events, and history.

## Consequences
City reads authoritative runtime projections and cannot become a second orchestrator, policy engine, or source of truth. No decorative building, agent, or metric may be represented as live unless backed by registry/read-model data. Task-specific dashboards are generated from relevant work context.
