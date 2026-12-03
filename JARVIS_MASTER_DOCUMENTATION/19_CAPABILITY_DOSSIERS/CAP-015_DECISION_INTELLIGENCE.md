# CAP-015 — Decision Intelligence

**Status:** Approved design. **Implementation authorization:** None.  
**Owner:** Decision Intelligence. **Dependencies:** Knowledge Verification, Evidence Provenance, Personal OS, Temporal Intelligence, What-if Engine and governance.

## Mission
Help the user make complex decisions by clarifying objectives, options, constraints, trade-offs, uncertainty, reversibility and consequences. The capability structures judgment; it does not decide on the user's behalf.

## Decision record
Decision ID; owner; question; context; objectives; constraints; options; no-action option; criteria and weights if user-approved; evidence; assumptions; stakeholders; dependencies; time horizon; risks; reversibility; resource/cost impact; recommendation; dissent; approval status; outcome and review date.

## Workflow
Frame decision → confirm objectives and constraints → identify options → gather/verify evidence → expose assumptions → assess impacts and uncertainty → simulate scenarios → compare trade-offs → present recommendation and dissent → user decides → record decision → monitor outcomes and learn.

## Methods
Use decision tables, weighted criteria, expected value, sensitivity analysis, scenario planning, pre-mortem, regret analysis and reversible/irreversible classification where appropriate. Explain method limitations. Do not invent numeric weights or probabilities.

## Human control
The user can change criteria, add options, reject recommendation, defer or choose no action. Model confidence and agent consensus are advisory. Decisions with financial, legal, medical, safety or external consequences require appropriate safeguards and explicit approval before action.

## Temporal and reality context
Record decision date/time zone, validity horizon, trigger conditions and review date. If assumptions or facts change, mark the decision for reconsideration rather than silently rewriting history.

## Acceptance
Traceable evidence and assumptions, visible no-action option, transparent trade-offs, sensitivity to criteria, preserved dissent, user override and outcome review.
