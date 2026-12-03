# CAP-016 — What-if Scenario Engine

**Status:** Approved design. **Implementation authorization:** None.  
**Owner:** Simulation and Decision Intelligence. **Dependencies:** Digital Twin, Reality Versioning, Systemic Risk, Evidence and resource scheduler.

## Mission
Explore alternative assumptions and possible outcomes before a decision. What-if scenarios are analytical artifacts, not predictions guaranteed to occur and not commands to mutate real systems.

## Scenario model
Scenario ID/version; baseline snapshot; question; variables; parameter ranges; constraints; causal assumptions; external factors; time horizon; model/twin version; evidence; uncertainty; run configuration; resource budget; outputs; sensitivity; limitations and provenance.

## Scenario types
Baseline/continue-as-is; optimistic/pessimistic bounds; stress test; intervention; counterfactual; resource-constrained; dependency failure; policy change proposal (simulation only); and branching alternatives.

## Workflow
Choose baseline → define variable → document assumption → select model/fidelity → validate inputs → isolate branch → execute bounded run → analyze sensitivity/uncertainty → compare outcomes → independent review → create decision proposal. Scenario result never authorizes real-world execution.

## Comparison
Show what changed, why, model validity, uncertainty bands where justified, side effects, dependencies, reversibility and resource impact. Avoid false precision and misleading visualizations. Distinguish model-generated assumptions from observed facts.

## Governance
No production credentials, unapproved external data, uncontrolled network, unbounded compute or hidden state mutation. Merging a scenario into a live project is a separate proposal with normal approval.

## Acceptance
Reproducible scenario, baseline lineage, parameter disclosure, bounded execution, uncertainty representation, branch isolation and no automatic real-world effect.
