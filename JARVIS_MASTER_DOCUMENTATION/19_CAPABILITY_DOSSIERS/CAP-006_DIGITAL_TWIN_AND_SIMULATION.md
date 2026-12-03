# CAP-006 — Digital Twin and Simulation

**Status:** APPROVED DESIGN. **Implementation authorization:** None. **Primary owner:** Simulation Services.

## Purpose
Model selected systems and compare hypothetical scenarios using declared snapshots, assumptions, constraints and model versions.

## Interfaces
Consumes authorized snapshots, entity/dependency graphs, parameters and resource budgets. Produces scenario outputs, sensitivity, uncertainty, reproducibility manifest and merge proposals.

## Data
Observed state, inferred state, assumptions and simulated values are distinct. Each snapshot includes source hash, captured time, model version, valid-time, confidence and branch lineage.

## Security and authority
Simulation is isolated and production-read-only. No live credentials or write routes. A scenario result is not a prediction guarantee or approval. Any production change is a separate work package.

## Resource model
Simulation CPU/RAM, run duration, scenario count, storage and compute budget. Use deterministic seeds where possible; cap search and stop on budget.

## Failures
Invalid baseline → abort; model drift → flag; non-deterministic result → record seed/variance; incomplete data → disclose uncertainty; resource exhaustion → partial result clearly labeled.

## Acceptance
Reproducible baseline, assumption traceability, uncertainty/sensitivity, branch isolation, no production mutation and human-reviewed merge proposal.
