# Policy Engine & Human Approval Governance

**Document ID:** JVC-SGR-003 | **Status:** Design specification

## 1. Purpose

Define how policy decisions and human approvals control actions. The approved autonomy mode is **Suggest**: JARVIS may observe permitted information, research, analyze, discover opportunities, simulate and propose; execution of gated actions requires explicit approval.

## 2. Separation of duties

- Policy Engine determines whether an operation is permitted under current rules.
- Approval Engine records a human decision for a specific request.
- Tool Broker enforces the decision at the point of execution.
- Audit Ledger records the request, decision, approval and outcome.
- Mission Orchestrator coordinates but cannot bypass these authorities.

Approval cannot override a hard policy denial. A policy allow does not replace a required approval.

## 3. Approval request contract

A request must show:
- exact action and target;
- reason and expected outcome;
- files/data/services affected;
- scope and exclusions;
- reversibility and rollback limitations;
- data leaving the device, if any;
- estimated cost/resource use;
- risk classification;
- requested time window;
- evidence and plan reference.

The user must be able to approve, reject, defer or request changes.

## 4. Approval binding

An approval is bound to:
- one principal or explicitly named executor class;
- one mission/task;
- one operation and target scope;
- exact material parameters or a bounded parameter schema;
- maximum count/amount where relevant;
- policy version;
- expiry;
- one-time or explicitly limited use;
- approver identity and audit reference.

Any material change to target, scope, data class, cost ceiling or side effect invalidates the approval and requires a new request.

## 5. Approval lifecycle

`Draft → Submitted → Pending → Approved | Rejected | Expired | Withdrawn → Consumed`

An approval may also be `Revoked` before consumption. Consumption is atomic with the execution authorization check where feasible. A stale or consumed approval cannot be reused.

## 6. Autonomy classes

- **A0 — Observe:** inspect permitted state and report.
- **A1 — Analyze:** reason, compare, research within granted read scopes.
- **A2 — Propose:** prepare plans, drafts, simulations and recommendations.
- **A3 — Approved execution:** execute only the exact approved action.
- **A4 — Prohibited self-authorization:** agent or runtime expands scope or grants itself authority.

JARVIS operates proactively within A0–A2 where permitted. A3 requires explicit user approval according to the operation's risk. A4 is forbidden.

## 7. Approval UX requirements

Approval prompts must be concise but complete, avoid dark patterns and never preselect a destructive option. The UI must distinguish:
- approve once;
- approve bounded repeated operation (only where policy allows);
- reject;
- edit scope;
- inspect details.

Voice approval requires robust confirmation of the action and target; ambiguous or high-risk voice commands should require a visual or secondary confirmation. Wake-word detection alone is never approval.

## 8. Failure behavior

If approval service is unavailable, gated execution is blocked. If policy version changes after approval, re-evaluate. If the user cancels after an external call has begun, reconcile outcome rather than claiming rollback. If the approval response is ambiguous, treat it as not approved.

## 9. Acceptance criteria

- Every gated execution has a valid, matching approval.
- Approval scope changes invalidate prior approval.
- No approval can override policy denial.
- Voice wake-word or casual acknowledgement cannot approve a consequential action.
- User can inspect why approval was requested and what happened afterward.
