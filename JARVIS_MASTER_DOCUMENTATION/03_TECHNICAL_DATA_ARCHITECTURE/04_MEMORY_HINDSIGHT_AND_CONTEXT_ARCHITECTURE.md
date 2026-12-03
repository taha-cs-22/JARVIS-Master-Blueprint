# Memory, Hindsight and Context Architecture

**Status:** APPROVED DESIGN. **Provenance:** Newly authored synthesis. **Implementation authorization:** None.

## Memory classes
Authoritative decision records; session context; episodic experiences; semantic/knowledge projections; task-local working memory; optional external cumulative memory. These classes have different retention and authority.

## Access flow
Caller identity → purpose and project scope → policy/data-class check → retrieve authorized records → rank with freshness/provenance → return claims with source links and uncertainty → audit sensitive access. Memory cannot supply approval or permissions.

## Hindsight adapter
Dedicated adapter isolates vendor API and schema. Initial implementation target is deterministic mock backend and contract tests. Real backend requires separate approval for hosting, data egress, embeddings/reranking, cost, retention, and security. No direct Hindsight calls from agents/UI/tools.

## Isolation and privacy
Project banks isolated by default. Cross-project recall requires explicit policy and user consent. Redact before external processing; exclude secrets and restricted evidence. Retain only meaningful experiences. Provide inspect/export/correct/forget and deletion propagation.

## Failure behavior
If backend is unavailable, fall back only to explicitly permitted authoritative/session sources. Do not silently substitute another cloud service. Label partial recall and stale results.
