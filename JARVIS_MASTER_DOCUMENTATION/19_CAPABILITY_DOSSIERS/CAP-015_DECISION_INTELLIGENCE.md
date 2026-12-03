# CAP-015 — Decision Intelligence

**Status:** APPROVED DESIGN. **Implementation authorization:** None. **Primary owner:** Intelligence/Decision Services.

## Purpose
Help the user make complex decisions by structuring options, evidence, constraints, trade-offs, reversibility, uncertainty and consequences.

## Interfaces
Consumes a decision question, user-stated objectives, constraints, evidence assessments, scenario results and resource limits. Produces a decision brief, option matrix, sensitivity analysis, recommendation and unresolved questions.

## Method
Frame the decision → define success criteria → generate viable options → gather evidence → identify hard constraints → compare outcomes → test sensitivity → expose uncertainty → recommend → user decides.

## Governance
Decision support does not make the decision. Never silently change a goal, commitment, policy or investment. High-impact decisions require explicit user review and may require domain professional review.

## Data and resource model
Store options, criteria, weights, source refs, assumptions, score rationale, uncertainty, decision owner and review date. Compute and research budgets are bounded; avoid false precision.

## Failures
Missing criteria → ask; evidence conflict → present alternatives; unstable assumptions → scenario ranges; stale data → refresh; no defensible option → say so.

## Acceptance
Traceable evidence, explicit trade-offs, sensitivity, counterarguments, calibrated confidence and human-owned final decision.
