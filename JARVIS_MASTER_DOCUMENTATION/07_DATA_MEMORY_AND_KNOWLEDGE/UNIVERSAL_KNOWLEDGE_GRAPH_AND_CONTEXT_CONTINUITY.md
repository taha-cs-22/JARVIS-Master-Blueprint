# Universal Knowledge Graph and Context Continuity

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

## Universal Knowledge Graph
A shared semantic layer connects user-approved projects, goals, missions, artifacts, capabilities, agents, tools, evidence, claims, decisions, devices, and time-bounded relationships. Nodes and edges carry provenance, confidence, sensitivity, access policy, version, and valid-time intervals.

The graph is not a replacement for authoritative service databases. It is an indexed relationship model with source pointers. Updates are derived from source-of-truth events; stale edges are marked and reconciled. Retrieval enforces access before ranking.

## Universal Context Continuity
Context continuity allows an approved session/task to move across enrolled devices without leaking unrelated content or widening authority. A context package contains session/task IDs, minimal summary, current state, approved scope, relevant artifact pointers, provenance, expiry, and device trust requirement.

Unknown/revoked devices are denied. Sensitive content is minimized. Continuity never transfers credentials or approval authority by itself. The receiving device revalidates identity, policy, approval, and capability at the moment of action.
