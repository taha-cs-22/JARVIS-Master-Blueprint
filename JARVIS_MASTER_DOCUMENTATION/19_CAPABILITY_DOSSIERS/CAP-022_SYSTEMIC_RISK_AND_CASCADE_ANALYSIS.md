# CAP-022 — Systemic Risk and Cascade Analysis

**Status:** APPROVED DESIGN. **Implementation authorization:** None. **Primary owner:** Simulation/Governance.

## Purpose
Identify how failures, vulnerabilities, capacity limits, policy changes or provider outages can propagate across dependencies and affect missions, data, devices and user outcomes.

## Interfaces
Consumes versioned dependency graph, service health, resource budgets, incident records, digital-twin snapshots and declared scenarios. Produces fault trees, cascade paths, impact ranges, mitigation options and residual-risk records.

## Method
Map dependencies → define initiating event → identify propagation edges → estimate likelihood/impact with evidence → test scenarios → compare mitigations → report uncertainty and residual risk.

## Governance
Analysis is advisory. It cannot isolate systems, change routing, disable services or initiate remediation. Avoid false precision; distinguish measured failure rates from assumptions.

## Resource model
Graph size, scenario count, simulation time and telemetry retention. Use bounded analysis and preserve system headroom.

## Failures
Missing dependencies → coverage gap; stale health → lower confidence; uncertain propagation → scenario range; model invalid → no risk score.

## Acceptance
Traceable dependency paths, sensitivity analysis, counterfactuals, explicit unknowns, negative controls and human-approved mitigation packages.
