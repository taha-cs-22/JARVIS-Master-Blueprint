# JVC-04 Civilization District — Building Capability Blueprints

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

## B-04-01 Registry Hall
**Owner:** Civilization Registry. Canonical IDs, entity types, ownership, relationships, status, provenance. Inputs: approved registration events. Outputs: RegistryRecord/read models. Cannot mark unverified capability Active. Acceptance: unique IDs, lineage, reconciliation.

## B-04-02 Lifecycle Quarter
**Owner:** Capability Lifecycle Service. Proposed/reviewed/approved/active/deprecated/retired states, compatibility, migration, rollback. Inputs: descriptors, tests, security reviews, approvals. Outputs: lifecycle events. No self-activation or permission widening. Acceptance: compatibility matrix and reversible migration.

## B-04-03 Agent Commons
**Owner:** Agent Registry/Scheduler. Agent profiles, availability, assignments, skills, health, budgets. Inputs: runtime events. Outputs: workforce read model. Directors cannot grant permissions. Acceptance: no ghost agents; exact runtime mapping.

## B-04-04 Economy Exchange
**Owner:** Resource Manager. Reserve, measure, reconcile, forecast, stop thresholds. Inputs: budgets and telemetry. Outputs: resource ledger. Estimated/reserved/actual/remaining remain distinct. Acceptance: budget exhaustion and reconciliation.

## B-04-05 History Museum
**Owner:** Event/Archive Service. Event timeline, snapshots, search, replay, archive. Inputs: correlated events. Outputs: historical views. Corrections append; never silently rewrite. Acceptance: replay integrity and retention.
