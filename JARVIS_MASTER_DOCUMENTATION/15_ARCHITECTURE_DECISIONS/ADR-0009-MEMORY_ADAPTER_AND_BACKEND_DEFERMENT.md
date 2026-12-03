# ADR-0009 — Memory Adapter and Backend Deferment

**Status:** Accepted design direction. **Implementation authorization:** Not granted.

## Context
JARVIS needs durable memory and knowledge, but the user wants to avoid premature infrastructure choices, unnecessary complexity and competing memory systems.

## Decision
Use a dedicated Hindsight client adapter boundary and a deterministic mock backend first. Defer real Postgres/Qdrant/n8n deployment and any vendor-specific production topology until separately reviewed and approved. Avoid creating multiple competing cumulative-memory engines.

## Architectural constraints
Domain services depend on JARVIS-owned contracts, not vendor types. Memory categories and authority boundaries remain explicit: working, episodic, semantic, procedural, project and civilization history. Hindsight is advisory context; it cannot authorize actions or override policy, current explicit user decisions or audit.

## Consequences
Mock-based tests are deterministic and offline. Adapter conformance tests must cover retrieval, write, update, deletion, provenance, sensitivity, retention and failure. Before selecting a real backend, evaluate data egress, hosting, license, security, retention, backup, operational burden, resource use, migration and cost.

## Rejected alternatives
Hard-coupling domain logic to a specific vector database or workflow platform; running multiple overlapping memory engines without clear ownership; and deploying infrastructure before need is proven.

## Revisit
A real backend proposal requires benchmark evidence, data-flow review, migration/rollback plan, resource/cost assessment and explicit user approval.
