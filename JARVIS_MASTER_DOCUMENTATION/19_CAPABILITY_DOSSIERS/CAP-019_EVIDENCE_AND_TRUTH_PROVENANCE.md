# CAP-019 — Evidence and Truth Provenance

**Status:** APPROVED DESIGN. **Implementation authorization:** None. **Primary owner:** Data/Governance.

## Purpose
Preserve the origin, integrity, context and verification status of evidence and claims throughout ingestion, transformation, analysis, storage and export.

## Evidence envelope
Evidence ID; source and locator; captured/observed/recorded time; content hash; method/tool version; scope; actor; sensitivity; license; chain-of-custody; redaction; confidence basis; related claims; retention.

## Interfaces
Consumes source captures, tool outputs, user-provided records and artifacts. Produces immutable evidence records, provenance edges, claim assessments and integrity warnings.

## Governance
Do not overwrite original evidence with normalized interpretations. Keep raw and derived forms linked. Hashes establish byte integrity, not truth. Model-generated statements are not primary evidence.

## Failure behavior
Hash mismatch → quarantine; missing source → unverified; chain gap → disclose; conflicting records → preserve both; expired license → restrict reuse.

## Acceptance
End-to-end lineage, hash verification, source attribution, transformation history, redaction audit and export provenance.
