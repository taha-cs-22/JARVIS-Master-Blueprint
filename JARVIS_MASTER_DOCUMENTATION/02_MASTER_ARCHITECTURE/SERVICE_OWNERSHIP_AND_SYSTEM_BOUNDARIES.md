# Service Ownership and System Boundaries

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

| Service | Owns | Must not own |
|---|---|---|
| Runtime Supervisor | Process lifecycle, singleton, health | User approval |
| Conversation Runtime | Dialogue/session state | Policy grants |
| Intelligence Orchestrator | Intent, plans, decomposition | Unrestricted execution |
| Model Gateway | Provider selection and normalized inference | Authorization or memory truth |
| Policy Engine | Action classification and allow/deny | Research or UI state |
| Approval Service | Human approval records and expiry | Agent self-approval |
| Action Gate | Final execution check and dispatch | Policy authoring |
| Agent Scheduler | Queue, budgets, concurrency | Permission escalation |
| Tool Registry | Tool metadata and contracts | Authorization alone |
| Memory Service | Memory lifecycle and retrieval | Policy authority |
| Knowledge Verification | Claim/evidence assessment | Source ownership |
| Audit Ledger | Append-only decision/action evidence | Silent correction/deletion |
| Resource Manager | Budgets and capacity | Hidden provider/data changes |
| Civilization OS | Registry/lifecycle/city projection | Runtime orchestration or policy |
| Desktop Client | Presentation and user input | Authoritative mission state |
| Device Gateway | Enrollment/trust/handoff | Shared identity authority |

Every service has one authoritative owner. Other components consume typed APIs/events or read models. Avoid circular synchronous dependencies. Notifications are not commands. No service writes another service's private store.

Policy, approval, audit, identity, or action-gate failures block consequential execution. UI failure does not terminate runtime. Provider failure does not corrupt session state. Memory failure does not grant broader access. City rendering failure does not affect missions.

Acceptance: explicit ownership, acyclic critical synchronous dependencies, contract tests for access boundaries, and failure-injection evidence.
