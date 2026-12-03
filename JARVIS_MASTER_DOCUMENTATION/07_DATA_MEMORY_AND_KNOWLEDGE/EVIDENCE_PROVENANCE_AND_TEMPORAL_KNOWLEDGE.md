# Evidence Provenance and Temporal Knowledge

**Status:** APPROVED DESIGN  
**Provenance:** Newly authored integration.  
**Implementation authorization:** None.

## Evidence record
Every evidence item should carry stable ID, source URI or source identity, capture time, author/collector, content hash where applicable, extraction method, scope, sensitivity, access policy, version, integrity status, confidence, verification status, related entities/claims, and retention class.

## Claim lifecycle
Observed → Extracted → Candidate Claim → Corroborated / Contradicted / Unverified → Accepted for a defined purpose / Rejected / Superseded. A claim may be valid only for a time interval and context. Confidence is not truth; source authority and independent corroboration matter.

## Temporal dimensions
Record event time, observation time, ingestion time, valid-from/to, expiry, and last verification. Distinguish “true at the time” from “currently true.” Stale facts must be flagged, not silently reused.

## Contradictions
Preserve competing claims with provenance. Resolve by source quality, temporal validity, scope, independent evidence, and explicit review. Do not erase historical truth states when a fact changes.

## Integration
Evidence & Truth Provenance extends the knowledge verification engine and audit ledger. Temporal Intelligence extends existing event, scheduling, and commitment services. Neither creates a duplicate authoritative store.
