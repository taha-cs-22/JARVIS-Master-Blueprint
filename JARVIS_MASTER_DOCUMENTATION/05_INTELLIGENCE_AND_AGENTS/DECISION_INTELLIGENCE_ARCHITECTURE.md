# Decision Intelligence Architecture

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

## Purpose
Decision Intelligence helps the user frame choices, expose assumptions, compare options, and understand consequences. It supports human judgment; it does not become an autonomous authority over personal or consequential decisions.

## Decision record
A decision contains: decision ID; question; decision owner; deadline; context snapshot; options; constraints; objectives; criteria and weights; hard constraints; evidence; assumptions; uncertainty; reversibility; stakeholders; risks; expected consequences; recommendation; dissenting views; approval and outcome review.

## Workflow
1. Clarify what must be decided and who owns it.
2. Separate goals, constraints, preferences, and non-negotiable boundaries.
3. Generate a bounded option set, including “do nothing,” defer, and gather more evidence.
4. Define evaluation criteria before scoring options to reduce confirmation bias.
5. Identify missing information and estimate value of information.
6. Compare scenarios, sensitivity, downside, opportunity cost, and reversibility.
7. Present a recommendation with evidence, assumptions, confidence, and reasons against it.
8. Human chooses, defers, modifies, or rejects.
9. Record the decision and later compare predicted versus actual outcomes.

## Analysis methods
Weighted criteria, constraint satisfaction, decision trees, expected value, sensitivity analysis, scenario analysis, regret analysis, and qualitative trade-off matrices may be used where appropriate. Numeric scores must disclose their scale and assumptions. Do not manufacture precision for subjective criteria.

## Guardrails
No hidden objective weighting; no coercive language; no treating historical user behavior as consent; no automatic action on behalf of the user. Financial, legal, medical, employment, safety, and high-impact choices require explicit uncertainty and human/professional review. Conflicts between objectives remain visible.

## Acceptance
Reproducible comparison from a frozen context snapshot; transparent weights; option-set challenge; sensitivity to changed assumptions; clear dissent and uncertainty; no execution without a separate approval record.
