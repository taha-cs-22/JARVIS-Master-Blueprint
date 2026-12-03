# JSON Schema Catalog

**Status:** 28 initial machine-readable contracts; JSON text syntax validated. **Implementation authorization:** None.

All files in jsonschema use JSON Schema Draft 2020-12. They are conceptual starting contracts, not production-frozen APIs. Syntax parsing does not prove meta-schema validity, instance conformance, authorization correctness, or compatibility.

| Schema | Purpose |
|---|---|
| mission.schema.json | Mission objective, scope, status, acceptance |
| work_package.schema.json | Bounded delegated work |
| agent_descriptor.schema.json | Agent identity, skills, tools, permissions, budgets |
| approval_record.schema.json | Exact human approval |
| event_envelope.schema.json | Versioned event and provenance |
| evidence_record.schema.json | Evidence provenance, hash, scope |
| device_context_package.schema.json | Scoped cross-device context |
| resource_budget.schema.json | Resource/cost ceiling |
| capability_descriptor.schema.json | Capability lifecycle and compatibility |
| claim_assessment.schema.json | Evidence-based claim status |
| reality_branch.schema.json | Versioned reality/simulation branch |
| decision_record.schema.json | Options, criteria, uncertainty, human decision |
| tool_descriptor.schema.json | Tool schema, permissions, side effects |
| policy_decision.schema.json | Policy allow/deny and scope |
| memory_record.schema.json | Memory category, scope, retention |
| knowledge_entity.schema.json | Knowledge graph entity |
| audit_event.schema.json | Attributable action/decision audit |
| incident_record.schema.json | Defensive incident lifecycle |
| artifact_manifest.schema.json | Artifact identity, hash, ownership |
| simulation_result.schema.json | Branch-bound scenario result |
| notification_record.schema.json | Notification class, urgency, expiry |
| connector_grant.schema.json | Connector scope and consent |
| skill_descriptor.schema.json | Reusable skill contract |
| spatial_entity.schema.json | City/world/district/building registry |
| source_record.schema.json | External/internal source provenance |
| work_result.schema.json | Work package output and verification |
| api_error.schema.json | Normalized API/IPC error |
| connector_descriptor.schema.json | Connector capability and lifecycle |

## Governance
Schemas require meta-schema validation, semantic review, instance fixtures, compatibility tests, versioning, and migration plans before implementation. Unknown fields should be rejected for security-sensitive commands. Never include secrets or raw personal content in examples.

## Remaining schema families
Workflow definition; policy bundle; approval request; notification policy; device enrollment; accessibility profile; project/goal/commitment; city building blueprint; resource usage; simulation snapshot; scenario parameter set; architecture change proposal; benchmark run; domain competency; data sovereignty request; export package; retention/deletion job.
