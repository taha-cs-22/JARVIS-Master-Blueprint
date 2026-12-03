# Capability Lifecycle and Compatibility Governance

**Status:** APPROVED DESIGN SCOPE. **Implementation authorization:** None.

## Capability identity
Every capability has a stable ID, semantic version, owner, purpose, inputs/outputs, API/event contracts, dependencies, permissions, data classes, resource envelope, health indicators, tests, license/supply-chain references, and lifecycle status.

## Lifecycle
Proposed → Designed → Reviewed → Approved → Available → Active → Deprecated → Retired. Quarantined and Disabled are orthogonal operational states. A capability cannot become Available until contract, security, privacy, resource, accessibility, and acceptance gates pass.

## Compatibility
Declare supported runtime/API/schema versions; required capabilities; optional integrations; migration path; and known incompatibilities. Use semantic versioning where meaningful, explicit schema versions, and contract tests. Breaking changes require migration plans and a rollback window.

## Dependency health
Detect abandoned dependencies, license changes, known vulnerabilities, API drift, transitive dependency changes, and resource regressions. A dependency update is a proposed change, not an automatic update.

## Rollout
Use feature flags, canary scope, health checks, reversible migrations, and staged exposure. Disablement must stop new work safely and reconcile in-flight tasks. Preserve audit and user data according to retention policy.

## Governance
Only the human owner approves consequential lifecycle transitions. Meta-Architecture can identify and propose changes but cannot approve its own proposals. Capability status never widens permissions.

## Acceptance
Registry completeness; compatibility matrix; reproducible migration tests; dependency risk visibility; rollback test; and audit evidence for every consequential transition.
