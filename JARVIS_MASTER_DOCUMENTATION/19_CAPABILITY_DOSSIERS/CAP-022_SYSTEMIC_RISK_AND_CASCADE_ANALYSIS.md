# CAP-022 — Systemic Risk and Cascade Analysis

**Status:** Approved design. **Implementation authorization:** None.  
**Owner:** Risk Intelligence and Resilience. **Dependencies:** Knowledge Graph, Digital Twin, Decision Intelligence, evidence and temporal model.

## Mission
Identify how local failures, changes or decisions may propagate through connected capabilities, services, agents, data, projects, external providers and user commitments. Surface second-order and cascading effects before approval.

## Risk graph
Model nodes for services, capabilities, data assets, identities, providers, devices, projects, missions and dependencies. Edges represent runtime dependency, data flow, trust, resource competition, contractual dependency and temporal coupling. Every edge has source, confidence, freshness and criticality.

## Analysis
Failure mode and effects analysis; dependency critical paths; single points of failure; blast-radius estimation; correlated failures; common-cause analysis; resource contention; cascading permissions/data exposure; temporal deadline propagation; recovery bottlenecks and scenario stress tests.

## Risk record
Hazard, initiating event, affected assets, propagation path, likelihood basis, impact dimensions, uncertainty, controls, detection, mitigation, residual risk, owner, evidence and review date. Distinguish measured likelihood from qualitative judgment.

## Decision support
Compare mitigations, redundancy, isolation, graceful degradation, rollback and no-change. Simulate plausible cascades where data permits. Recommendations state assumptions and model limits; no risk score alone authorizes action.

## Governance
Risk models are advisory. Containment, shutdown, migration, spending and policy changes require explicit authorization. Sensitive topology is access-controlled.

## Acceptance
Traceable dependency graph, reproducible blast-radius analysis, uncertainty disclosure, scenario validation, prioritized mitigations and no autonomous consequential response.
