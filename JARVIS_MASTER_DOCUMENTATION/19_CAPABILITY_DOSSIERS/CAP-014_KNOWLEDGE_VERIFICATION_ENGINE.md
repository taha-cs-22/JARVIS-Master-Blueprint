# CAP-014 — Knowledge Verification Engine

**Status:** Approved design. **Implementation authorization:** None.  
**Owner:** Knowledge Integrity. **Dependencies:** Evidence Provenance, Knowledge Graph, source registry, temporal intelligence and decision intelligence.

## Mission
Evaluate the support, freshness, consistency and reliability of material claims used by JARVIS. The engine makes epistemic status explicit; it does not promise certainty or replace domain experts.

## Claim workflow
Extract claim → normalize scope and time → identify required evidence class → retrieve independent sources → inspect provenance/license/freshness → compare support and refutation → test contradictions → assess uncertainty → assign verification state → record rationale and review date.

## Verification states
Unreviewed; source-checked; independently corroborated; partially supported; disputed; contradicted; stale; unverifiable; withdrawn. Confidence score, where used, includes a human-readable rationale and is not a substitute for state.

## Source quality
Assess primary/secondary nature, authority, method, recency, independence, conflicts of interest, sample size, reproducibility, geographic/temporal scope and license. Multiple copies of the same source are not independent corroboration. Community reports may reveal experience or sentiment but do not automatically establish factual claims.

## Claim granularity
Break compound statements into atomic claims. Link each claim to evidence supporting or challenging it. Preserve exceptions, context and uncertainty. A citation must support the exact proposition, not merely mention the topic.

## Risk-based verification
Higher consequence requires stronger evidence and independent review. Critical safety, security, legal or financial claims require explicit limitations and appropriate professional review. When evidence is insufficient, say so and avoid fabricated precision.

## Failure behavior
Source unavailable → unverifiable. Evidence stale → flag. Sources conflict → preserve competing claims. Retrieval access denied → do not bypass. Model extraction uncertain → require human confirmation.

## Acceptance
Claim-level evidence mapping, independent-source detection, freshness tracking, contradiction preservation, reproducible verification rationale and honest uncertainty.
