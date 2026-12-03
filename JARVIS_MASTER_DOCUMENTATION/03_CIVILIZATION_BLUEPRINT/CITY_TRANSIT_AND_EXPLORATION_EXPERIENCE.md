# City Transit and Exploration Experience

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

## Transit classes
- **Physical Transit:** spatial navigation between districts/buildings.
- **Neural Transit:** transitions between conversational topics and task context.
- **Knowledge Transit:** graph traversal across claims, evidence, entities, and artifacts.
- **Trust Transit:** visible boundaries showing which principals/capabilities may access a resource.
- **Mission Transit:** dependency and handoff paths across work packages and agents.

## Route model
A route has origin/destination IDs, route class, prerequisites, access scope, status, estimated effort where grounded, and related mission/context. A visual route is not a permission grant.

## Exploration
Users can freely inspect public-to-user city projections. Restricted building details require authorization. Discovery views show unknowns, related capabilities, dependencies, and provenance.

## Wayfinding
Search by natural language, voice, entity, task, district, or artifact. Maintain a breadcrumb and conversational reference. "Take me to the work on X" resolves to the relevant mission/project view without starting execution.

## Acceptance
Routes preserve access control; navigation is reversible; cross-layer relationships are explained; no invented travel metrics; keyboard and voice wayfinding supported.
