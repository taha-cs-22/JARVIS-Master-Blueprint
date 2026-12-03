# Core Domain Contracts

**Status:** APPROVED DESIGN — conceptual schemas. **Implementation authorization:** None.

## Common envelope
```yaml
id: stable-opaque-id
schema_version: semver
created_at: timestamp
updated_at: timestamp
actor_id: principal-id
scope_id: project-or-session-id
sensitivity: public|internal|personal|sensitive|secret|restricted
provenance: source-reference
lifecycle_state: domain-state
correlation_id: trace-id
```

## Mission
```yaml
mission_id: id
objective: string
scope: {targets: [], allowed_actions: [], exclusions: []}
approval_ref: approval-id
budget: {time: number, tokens: number, cost_limit: number}
acceptance: [{criterion: string, verification: string}]
status: draft|approved|running|blocked|verifying|completed|partial|failed|cancelled
```

## Agent descriptor
```yaml
agent_id: id
version: semver
role: string
skills: []
tool_allowlist: []
memory_scope: []
permission_ceiling: []
resource_budget: {}
output_schema_ref: schema-id
audit_principal: principal-id
```

## Evidence
```yaml
evidence_id: id
source: uri-or-source-id
captured_at: timestamp
content_hash: sha256
method: string
scope: string
confidence: number
verification: unverified|corroborated|contradicted|verified
valid_from: timestamp
valid_to: timestamp|null
```

## Approval
```yaml
approval_id: id
approver: human-principal
mission_or_action: id
target_scope: []
allowed_actions: []
data_destinations: []
budget: {}
expires_at: timestamp
revocable: true
policy_snapshot: version
audit_ref: id
```

These are conceptual examples. Final machine schemas require versioning, validation, migration, privacy review, and contract tests.
