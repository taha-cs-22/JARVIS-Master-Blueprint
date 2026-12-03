# ADR-0004 — JARVIS City as Runtime Projection

**Status:** Accepted user decision. **Decision class:** Architectural invariant. **Implementation authorization:** Not granted.

## Context
The user wants “Show work” to reveal the virtual civilization and its active buildings, agents, missions and systems—not a generic command center. The City is intended to make the platform's internal organization understandable.

## Decision
“Show work” opens JARVIS City. City visualizes registered runtime entities, capabilities, missions, agents, resources, events, relationships and history. City is a read-model/projection of authoritative services.

## Hard boundary
City is not a second source of truth, orchestrator, policy engine, scheduler, identity provider or execution authority. UI actions submit intents to governed services. Building/agent presence is not evidence of active work unless supported by live registry and telemetry.

## Consequences
Requires stable entity IDs, event-backed read models, freshness markers, source links, access-filtered spatial views and contextual dashboards. A requested dashboard may focus a task, building, factory, agent, project, idea or system. Restricted data must not leak through counts, labels or spatial inference.

## Rejected alternatives
A static decorative city disconnected from runtime was rejected. A City UI that directly dispatches tools or grants permissions was rejected.

## Revisit
The City metaphor and its authority boundary require explicit user approval to change.
