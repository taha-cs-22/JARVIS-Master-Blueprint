# Knowledge Verification Engine

**Status:** APPROVED DESIGN. **Provenance:** Newly authored detailed specification. **Implementation authorization:** None.

## Mission and boundary
The Knowledge Verification Engine evaluates whether claims are adequately supported, current, applicable, and internally consistent. It is not a general search engine, policy engine, or source of truth. It consumes claims and evidence references, returns a verification assessment, and preserves uncertainty. A model's confidence or repeated assertion is never verification.

## Core objects
- **Claim:** stable ID, normalized statement, subject/predicate/object where possible, scope, temporal validity, sensitivity, author, status.
- **Evidence item:** source identity, exact locator, captured timestamp, content hash, extraction method/version, quoted span or structured fact, access classification, provenance chain.
- **Assessment:** claim ID, supporting/refuting/qualifying evidence, source independence, freshness, applicability, confidence band, unresolved conflicts, reviewer, method version.
- **Verification policy:** source classes, minimum corroboration, freshness windows, domain-specific rules, human-review thresholds.

## Pipeline
1. Parse a statement into atomic claims without changing meaning.
2. Resolve entities, dates, units, scope, and ambiguous terms.
3. Identify evidence required for the claim type.
4. Retrieve only sources the requesting principal may access.
5. Preserve raw source references and hashes; normalize into derived facts.
6. Evaluate authority, independence, directness, recency, applicability, and contradiction.
7. Check whether multiple sources are genuinely independent rather than repeating one upstream report.
8. Assign state: UNASSESSED, INSUFFICIENT, SUPPORTED, CORROBORATED, CONTRADICTED, STALE, OUT_OF_SCOPE, or HUMAN_REVIEW_REQUIRED.
9. Produce an explanation that names missing evidence and uncertainty.
10. Record assessment version; new evidence creates a new assessment rather than silently rewriting history.

## Rules
- Distinguish source reliability from claim truth.
- A primary source can still be wrong, incomplete, or self-interested.
- Absence of evidence is not evidence of absence unless the search coverage supports that inference.
- Time-sensitive claims require freshness checks.
- Numerical claims require units, denominator, period, and method.
- Legal, medical, financial, safety, and other consequential domains require stricter thresholds and qualified human review.
- Conflicting authoritative sources remain conflicts until resolved; do not average them away.
- Generated summaries must link back to evidence and preserve caveats.

## Interfaces
`submit_claim`, `decompose_claim`, `retrieve_evidence`, `assess_claim`, `compare_sources`, `request_human_review`, `get_assessment_history`, `invalidate_stale_assessment`. All calls include principal, purpose, scope, correlation ID, and access policy.

## Acceptance
Tests cover fabricated citations, duplicate syndicated sources, stale facts, conflicting sources, unit mismatch, temporal scope, inaccessible evidence, malformed citations, partial search coverage, and prompt-injection text embedded in source material. Pass condition: every emitted conclusion is traceable to source evidence and uncertainty is explicit.
