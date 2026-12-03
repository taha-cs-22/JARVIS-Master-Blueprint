# Building Blueprint and Lifecycle Standard

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

## Building identity
Building ID, canonical name, district/neighborhood, purpose, capability IDs, owner/director, version, lifecycle, trust zone, data classes, and visibility policy.

## Operational model
- **Director:** coordinates and reports; cannot grant permissions.
- **Workforce:** agent roles and staffing profiles, each independently permission-bounded.
- **Facilities:** tools, services, labs, storage, interfaces.
- **Resources:** compute/RAM/storage/network/API/tokens/energy/cost/attention budgets.
- **Inputs/Outputs:** typed contracts and provenance.
- **Connections:** dependencies, event subscriptions, transit links.
- **Governance:** policies, approvals, audit, retention, data egress.
- **Performance:** measured health, throughput, latency, quality, resource use.
- **Memory:** scoped knowledge and historical events.
- **Accessibility:** navigation, captions, contrast, reduced motion, alternative interaction.

## Lifecycle
Proposed → Designed → Reviewed → Approved → Constructing → Active → Degraded/Paused → Retiring → Archived. A simulated building has a separate branch identity and cannot be mistaken for a production capability.

## Acceptance
No building is marked Active without a real capability registry entry, health source, owner, access model, acceptance evidence, and rollback/retirement plan. City graphics cannot fabricate workforce, resources, or performance.
