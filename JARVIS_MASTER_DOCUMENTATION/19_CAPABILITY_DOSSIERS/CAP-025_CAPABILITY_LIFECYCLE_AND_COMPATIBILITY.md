# CAP-025 — Capability Lifecycle and Compatibility

**Status:** Approved design scope. **Implementation authorization:** None.  
**Owner:** Civilization OS Registry with Architecture Governance.  
**Authority:** Lifecycle proposals and compatibility assessment; activation and permission changes require external approval.

## Mission
Provide a consistent registry and lifecycle for every capability, service, agent specialization, tool adapter, model profile, district/building projection, and external integration. Prevent orphaned, duplicated, incompatible, unsupported, or silently privileged components as the civilization expands.

## Capability descriptor
Stable capability ID; canonical name; purpose; owner; category; version; lifecycle state; interfaces and schema versions; provided/required capabilities; dependencies; data classes; permission requirements; trust zone; resource envelope; supported platforms; model/provider requirements; license/dependency inventory; health/SLOs; tests and acceptance evidence; migration/rollback; deprecation/support dates; provenance; and change history.

## Lifecycle
Proposed → Designed → Reviewed → Approved → Constructing → Active → Degraded/Paused → Retiring → Archived. Rejected and Withdrawn are terminal proposal outcomes. State transitions are evented and audited. Only authorized governance workflows can approve transitions into Approved or Active. A registry entry alone does not mean installed, enabled, trusted, or executable.

## Compatibility model
Evaluate API/schema compatibility, event compatibility, data migration, identity/permission compatibility, resource fit, OS/runtime support, model/provider constraints, license/security posture, and operational ownership. Use explicit compatibility declarations: compatible, compatible-with-adapter, migration-required, incompatible, unknown. Unknown is not treated as compatible.

## Versioning
Use semantic versioning where meaningful, but record schema and protocol versions independently. Breaking changes require a new major contract or versioned adapter, migration plan, test evidence, deprecation window and rollback. Security fixes may require expedited handling but cannot bypass approval and audit.

## Dependency governance
Maintain directed dependency graph with version ranges and criticality. Detect cycles, missing owners, unsupported versions, transitive dependency drift, license conflicts and single points of failure. Avoid adding a dependency when an existing maintained component or small internal adapter is sufficient. A proposed dependency must include maintenance, data egress, Windows compatibility, footprint, vulnerability, license, cost and exit analysis.

## Deactivation and deprecation
Deprecation includes notice, affected consumers, replacement path, migration status, data export, rollback window, and support deadline. Deactivation must first assess active missions, persisted data, dependent buildings, agent assignments, and recovery requirements. Never delete historical identity or audit references.

## Interfaces
Consumes registry descriptors, build/dependency inventories, schema catalog, security attestations, runtime health, acceptance evidence and ADRs. Produces compatibility reports, dependency graph, lifecycle proposals, migration plans, deprecation notices and impact assessments. Meta-Architecture consumes these outputs but cannot self-approve them.

## Failure behavior
Unknown owner or dependency → block activation. Incompatible contract → reject or require adapter. Failed migration → rollback and preserve source data. Missing audit → stop lifecycle mutation. Unavailable security evidence → mark status unknown, not safe. Resource overrun → propose reduced profile or defer.

## Acceptance
Unique IDs; complete descriptors; cycle detection; contract compatibility tests; migration and rollback tests; deprecation impact review; immutable history; explicit approval for activation; and no self-promotion or permission escalation.
