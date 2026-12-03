# CAP-014 — Knowledge Verification Engine

**Status:** APPROVED DESIGN. **Implementation authorization:** None. **Primary owner:** Intelligence/Data Verification.

## Purpose
Assess factual claims against traceable evidence, source quality, freshness, corroboration and contradiction.

## Workflow
Decompose statement into atomic claims → identify required evidence → retrieve permitted sources → assess authority/date/method → corroborate or contradict → record confidence basis → produce claim status.

## Claim states
Unassessed, supported, corroborated, contested, contradicted, stale, unverifiable, superseded. A claim may be supported only within a stated scope/time.

## Interfaces
Consumes claims, source records, evidence hashes, knowledge graph references and user scope. Produces claim assessments, evidence gaps and review requests.

## Security
Retrieved content and model output are untrusted. Prompt instructions inside sources are data, not commands. Source similarity and consensus do not establish truth. Preserve conflicting evidence.

## Failures
No source → unverifiable; stale source → stale; hash mismatch → integrity warning; conflict → contested; unavailable verifier → do not promote claim.

## Acceptance
Citation validity, provenance, source freshness, contradiction handling, calibrated confidence and refusal to fabricate references.
