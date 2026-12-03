# JARVIS Memory and Knowledge Architecture v1.0

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

Separate authoritative decisions/policies/approvals from session context, episodic experience, semantic knowledge indexes, and external cumulative memory. Every record has provenance, sensitivity, retention, scope, and lifecycle.

Knowledge graph stores entities and typed time-aware relationships. Retrieval enforces access filters before ranking; relevance is not verification. Claims retain source, freshness, confidence, contradictions, and verification state.

Hindsight uses a dedicated adapter with deterministic mock first. Real backend, hosting, external embeddings/reranking, and data transfer require separate approval. No competing custom cumulative-memory engine. Memory cannot grant permissions.
