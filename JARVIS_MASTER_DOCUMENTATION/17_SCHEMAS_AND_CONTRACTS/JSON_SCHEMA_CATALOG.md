# JSON Schema Catalog

**Status:** 47 initial machine-readable contracts. **Dialect:** JSON Schema Draft 2020-12. **Implementation authorization:** None.

All schemas are conceptual contract baselines. JSON syntax parsing does not establish meta-schema validity, semantic correctness, runtime validation, or compatibility.

| Schema | Purpose |
|---|---|
| mission | Mission objective, scope, status, acceptance |
| work_package | Bounded delegated work |
| agent_descriptor | Agent identity, skills, tools, permissions, budgets |
| approval_record | Exact human approval |
| event_envelope | Versioned event and provenance |
| evidence_record | Evidence provenance, hash, scope |
| device_context_package | Scoped cross-device context |
| resource_budget | Resource/cost ceiling |
| capability_descriptor | Capability lifecycle and compatibility |
| claim_assessment | Evidence-based claim status |
| reality_branch | Versioned reality/simulation branch |
| decision_record | Options, criteria, uncertainty, human decision |
| tool_descriptor | Tool schema, permissions, side effects |
| policy_decision | Policy allow/deny and scope |
| memory_record | Memory category, scope, retention |
| knowledge_entity | Knowledge graph entity |
| audit_event | Attributable action/decision audit |
| incident_record | Defensive incident lifecycle |
| artifact_manifest | Artifact identity, hash, ownership |
| simulation_result | Branch-bound scenario result |
| notification_record | Notification class, urgency, expiry |
| connector_grant | Connector scope and consent |
| skill_descriptor | Reusable skill contract |
| spatial_entity | City/world/district/building registry |
| source_record | External/internal source provenance |
| work_result | Work package output and verification |
| api_error | Normalized API/IPC error |
| connector_descriptor | Connector capability and lifecycle |
| workflow_definition | Versioned workflow, steps, dependencies, approval points |
| policy_bundle | Versioned policy rules and lifecycle |
| approval_request | Human approval request with exact scope and destinations |
| notification_policy | Channels, quiet hours, urgency and digest preferences |
| device_enrollment | Device identity, trust state and capabilities |
| accessibility_profile | User accessibility and presentation preferences |
| project | User-owned project, goals, missions and artifacts |
| goal | Desired outcome, metrics, horizon and evidence |
| commitment | Time-bound commitment with timezone and recurrence |
| city_building_blueprint | Building purpose, district, facilities and lifecycle |
| resource_usage | Measured/estimated/reserved/consumed resource observation |
| simulation_snapshot | Immutable source-state snapshot for simulation |
| scenario_parameter_set | Reproducible scenario inputs and baseline |
| architecture_change_proposal | Proposed architecture change, risk and rollback |
| benchmark_run | Reproducible benchmark execution and metrics |
| domain_competency | Competency definition, prerequisites and evidence |
| data_sovereignty_request | Access/export/correction/restriction/deletion request |
| export_package | Scoped export manifest and integrity metadata |
| retention_job | Approved retention/archive/redaction/deletion workflow |

## Security-sensitive schema rules
Reject unknown fields for action, approval, policy, connector, device-trust, and data-transfer commands. Never put secrets or raw personal content in schema examples. Validate identity, scope, ownership, expiry, provenance, and policy at runtime; schema validity alone is not authorization.

## Required validation pipeline
1. Parse JSON.
2. Validate against Draft 2020-12 meta-schema.
3. Run positive and negative instance fixtures.
4. Test cross-field and policy invariants.
5. Test backward/forward compatibility.
6. Generate contract tests for API and event consumers.
7. Record schema hash, validator version, test results, and migration plan.

## Remaining work
Additional specialized schemas may be required for connector sync cursors, project milestones, routine definitions, capability health, city event state, architecture dependency graphs, and detailed simulation calibration. Add only when a concrete service contract needs them.
