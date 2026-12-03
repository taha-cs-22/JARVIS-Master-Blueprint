# Service Boundaries and Component Catalog

**Status:** APPROVED DESIGN. **Provenance:** Newly authored. **Implementation authorization:** None.

| Component | Owns | Must not own |
|---|---|---|
| Conversation Orchestrator | Dialogue state, intent, clarifications | Permissions or execution |
| Mission Service | Mission/work-package lifecycle | Approval decisions |
| Policy/Authorization | Policy evaluation and scope | Tool execution |
| Approval Service | Human consent records, expiry/revocation | Self-approval |
| Action Gate | Final authorization enforcement | Policy authoring |
| Agent Registry/Scheduler | Agent descriptors, budgets, dispatch | Permission elevation |
| Model Gateway | Provider routing and inference contract | Agent policy |
| Tool Registry/Adapter Host | Tool metadata and invocation boundary | Approval bypass |
| Memory Service | Memory lifecycle and adapter calls | Authorization truth |
| Knowledge Service | Entities, relations, retrieval | Unverified claim promotion |
| Evidence/Audit | Provenance and append-only event record | Secret retention |
| Resource Manager | Measured budgets and scheduling | Fabricated metrics |
| UI/Presence | Rendering and user input | Authoritative mission state |
| Observability | Health and diagnostics | Credential capture |

## Contract principles
Each component has a single owner, explicit API, data classification, allowed callers, idempotency semantics, failure behavior, metrics, tests, and version policy. Cross-domain writes occur through the owning service. Avoid shared mutable state and direct database writes from agents/UI.

## Extension policy
New components require a capability gap, reuse assessment, threat model, resource estimate, dependency review, acceptance criteria, and ADR. Prefer extending an existing service when responsibilities remain cohesive.
