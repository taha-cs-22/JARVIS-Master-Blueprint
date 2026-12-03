# CAP-006 — Digital Twin and Simulation

**Status:** Approved design. **Implementation authorization:** None.  
**Owner:** Simulation Platform. **Dependencies:** Knowledge Graph, evidence, data sovereignty, isolated workers, versioning and risk analysis.

## Mission
Create validated digital representations of systems and processes so JARVIS can explore behavior, test hypotheses and compare possible futures before recommending real-world action.

## Twin definition
Each twin declares target entity/system, purpose, boundary, fidelity, variables, inputs, outputs, assumptions, exclusions, model version, calibration, validation dataset, uncertainty, operating range, update cadence, owner, data class, execution isolation, resource budget and permitted side effects.

## Fidelity tiers
- Conceptual: qualitative relationships and explicit assumptions.
- Analytical: equations/rules and bounded calculations.
- Data-calibrated: parameters fitted to observed data with validation.
- Executable: controlled software model in an isolated environment.
- Operationally synchronized: updated from permitted live telemetry; highest privacy and reliability requirements.

A visually detailed twin is not necessarily accurate. State the tier and limits.

## Experiment lifecycle
Question → decision context → baseline → variable selection → data classification → model selection → calibration/validation → isolated run → sensitivity/uncertainty analysis → scenario comparison → independent review → recommendation. Real-world changes require separate approval and execution workflow.

## Branching and reproducibility
Each run captures code/model version, input snapshot references, parameters, random seed where applicable, environment, tool versions, resource usage and outputs. Reality branches preserve parent lineage and conflict details. Merge produces a proposal; it does not mutate production automatically.

## Safety and privacy
Default to synthetic/minimized data, no production credentials, no unrestricted network, resource caps, disposable workspaces and explicit tool grants. Sensitive telemetry requires purpose-specific authorization and retention.

## Quality
Measure calibration error, validation error, sensitivity, robustness, reproducibility, model discrepancy and data freshness. Do not invent confidence intervals or precision unsupported by the model.

## Acceptance
Repeatable runs, validated assumptions, visible uncertainty, isolation proof, bounded resources, lineage preservation and no direct production side effects.
