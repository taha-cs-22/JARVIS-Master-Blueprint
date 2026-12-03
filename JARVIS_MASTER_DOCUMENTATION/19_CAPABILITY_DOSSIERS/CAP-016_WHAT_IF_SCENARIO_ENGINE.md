# CAP-016 — What-if and Scenario Engine

**Status:** APPROVED DESIGN. **Implementation authorization:** None. **Primary owner:** Simulation Services.

## Purpose
Run bounded hypothetical scenarios against versioned baselines to explore consequences of alternative parameters and decisions.

## Interfaces
Consumes a baseline snapshot, model version, scenario parameters, assumptions, constraints and budget. Produces scenario result, variance, sensitivity, uncertainty, and reproducibility metadata.

## Controls
Scenario execution occurs in an isolated branch. No production write credentials. Every parameter, random seed, model version and input hash is recorded. Scenario output cannot be represented as certainty.

## Resource model
Cap scenario count, CPU/RAM, duration, storage and model/API use. Stop when budget is exhausted and mark partial results.

## Failures
Missing baseline → abort; invalid parameter → reject; model drift → flag; run timeout → partial; non-determinism → record variance.

## Acceptance
Repeatable scenario, comparison with baseline, sensitivity/uncertainty, branch isolation and no external side effects.
