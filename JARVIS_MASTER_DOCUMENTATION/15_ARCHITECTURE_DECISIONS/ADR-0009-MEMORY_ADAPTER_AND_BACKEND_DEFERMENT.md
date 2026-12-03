# ADR-0009 — Memory Adapter and Backend Deferment

**Status:** ACCEPTED DESIGN DIRECTION. **Implementation authorization:** None.

## Decision
Use a dedicated Hindsight client adapter and deterministic mock backend first. A real Postgres/Qdrant/n8n deployment is deferred and requires separate review/approval. Avoid creating competing cumulative-memory engines.

## Consequences
Core domain contracts must not depend on vendor-specific types. Tests use deterministic mocks. Data egress, hosting, retention, cost, and operational burden are reviewed before selecting a real backend.
