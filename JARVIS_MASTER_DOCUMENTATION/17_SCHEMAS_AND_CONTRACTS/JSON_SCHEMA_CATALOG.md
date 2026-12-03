# JSON Schema Catalog

**Status:** Initial machine-readable contract set. **Implementation authorization:** None.

The JSON Schema files in the adjacent jsonschema directory use JSON Schema Draft 2020-12 and are conceptual starting contracts, not yet production-frozen API versions.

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

## Governance
Schemas require semantic review, strict format validation, compatibility tests, and versioning before implementation. Unknown fields should be rejected for security-sensitive commands. Never include secrets or raw personal content in schema examples.

## Pending schema families
Tool descriptors and invocation; policy decisions; audit events; memory records; knowledge entities/relations; notifications; device enrollment; incident records; simulation snapshots/results; artifact manifests; accessibility profiles; connector grants; and lifecycle transitions.
