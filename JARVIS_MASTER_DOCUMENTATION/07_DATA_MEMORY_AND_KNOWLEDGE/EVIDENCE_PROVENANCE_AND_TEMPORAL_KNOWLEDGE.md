# Evidence Provenance and Temporal Knowledge

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

Evidence record: stable ID, source identity/URI, capture time, collector, content hash, extraction method, scope, sensitivity, access policy, version, integrity, confidence, verification status, related claims/entities, retention.

Claim lifecycle: Observed → Extracted → Candidate → Corroborated / Contradicted / Unverified → Accepted for a defined purpose / Rejected / Superseded. Claims may have valid-time intervals. Confidence is not truth.

Record event time, observation time, ingestion time, valid-from/to, expiry, last verification. Flag stale facts; preserve contradictions with provenance and resolve by source authority, temporal validity, scope, corroboration, and review.

Evidence & Truth Provenance extends Knowledge Verification and audit; Temporal Intelligence extends existing scheduling, events, and commitments. Neither creates duplicate authoritative stores.
