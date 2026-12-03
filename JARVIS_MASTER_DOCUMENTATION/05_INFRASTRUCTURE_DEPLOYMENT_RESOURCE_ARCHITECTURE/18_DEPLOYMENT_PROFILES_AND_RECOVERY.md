# Deployment Profiles and Recovery

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

## Profiles
1. **Local Core:** runtime, voice/wake, policy, audit, storage, desktop; hosted models optional and gated.
2. **Local + Hosted Models:** local control plane and data classification; approved provider inference through Model Gateway.
3. **Isolated Lab:** disposable workers, synthetic fixtures, mock services; no production credentials.
4. **Hybrid Extension:** optional trusted remote services/devices with explicit identity, scopes, egress, and cost.
5. **Future Distributed:** multiple execution nodes only after trust federation, resource accounting, consistency, and failure isolation are proven.

## Profile selection
Select based on data sensitivity, connectivity, user approval, hardware, latency, cost, and capability. Never silently move sensitive tasks to cloud or change profile to bypass a resource limit.

## Recovery objectives
Define per data/service class: RTO, RPO, backup cadence, restore priority, dependency order, and acceptable degraded mode. Values require measured operational requirements; do not invent them.

## Recovery sequence
Declare recovery context → freeze unsafe writes → preserve evidence → identify trusted backup/snapshot → verify integrity → restore dependencies in order → reconcile events/mission state → validate identity/policy/audit → run acceptance checks → report residual uncertainty → resume only approved work.

## Acceptance
Local-only mode, provider outage, offline behavior, backup restore, partial database corruption, stale event replay, device loss, and rollback rehearsal.
