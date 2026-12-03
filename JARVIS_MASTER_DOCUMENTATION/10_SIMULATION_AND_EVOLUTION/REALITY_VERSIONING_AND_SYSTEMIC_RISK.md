# Reality Versioning and Systemic Risk

**Status:** APPROVED DESIGN  
**Provenance:** Newly authored integration of approved capability additions.  
**Implementation authorization:** None.

## Reality versioning
Maintain named branches of plans, designs, configurations, city states, and digital-twin assumptions. Each branch records parent version, creator, timestamp, purpose, changed assumptions, evidence, and approval status.

Operations:
- Fork a scenario without mutating production reality.
- Compare branches and explain semantic differences.
- Merge only compatible changes after conflict review.
- Promote a branch only through explicit approval and normal governance.
- Roll back through a recorded inverse or recovery procedure where possible.

Simulation branches are never represented as actual deployed state.

## Systemic risk and cascade analysis
Model dependencies across agents, services, data, infrastructure, missions, devices, and external providers. Identify failure propagation, shared failure domains, single points of failure, correlated risks, blast radius, recovery dependencies, and time-to-impact estimates.

Outputs include assumptions, confidence, evidence, affected nodes, possible cascades, mitigations, residual risk, and uncertainty. Estimates must be labelled as model outputs, not measured facts.

## Boundaries
Risk analysis recommends and simulates mitigations; it does not execute them. A mitigation may be a separate mission requiring explicit approval. Avoid false precision and update models when real outcomes differ.
