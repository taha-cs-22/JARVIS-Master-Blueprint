# Mission, Agent and Work-Package Contracts

**Status:** APPROVED DESIGN — conceptual contract. **Implementation authorization:** None.

Mission fields: mission ID; owner principal; objective; intent; scope snapshot; exclusions; dependencies; work packages; approval reference; resource envelope; data classes; acceptance criteria; deadline/timezone; status; provenance; audit correlation.

Work package fields: package ID; mission ID; objective; exact targets; allowed/prohibited actions; inputs/outputs; tool allowlist; memory scope; permission ceiling; agent role; model profile; budget; timeout; cancellation behavior; acceptance; evidence requirements; rollback; approval ID; expiry.

Agent descriptor: stable ID/version; role; skill claims/evidence; model profile; allowed tools; permission ceiling; memory access; resource limits; output schema; audit principal; lifecycle; health; evaluation history.

Execution states: Draft → ReadyForReview → Approved → Queued → Running → Blocked/AwaitingApproval → Verifying → Completed/Partial/Failed/Cancelled → Archived. Runtime enforces transitions; model text does not.

Output envelope: structured result; artifacts; evidence references; assumptions; confidence; warnings; unresolved questions; resource use; tool trace; verification status; proposed next step.

Invariants: no agent self-approval; no hidden delegation; no scope widening; no direct database writes; no tool outside allowlist; no retry beyond budget; cancellation stops new actions and reconciles partial work.
