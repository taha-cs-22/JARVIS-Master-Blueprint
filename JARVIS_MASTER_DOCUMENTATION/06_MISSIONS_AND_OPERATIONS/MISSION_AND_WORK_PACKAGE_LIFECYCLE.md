# Mission and Work Package Lifecycle

**Status:** APPROVED DESIGN  
**Provenance:** Newly authored operational specification.  
**Implementation authorization:** None.

## Mission model
A Mission is a user-approved outcome with scope, purpose, owner, constraints, deadline (if any), risk, data class, budget, success criteria, and approval reference. A Work Package is a bounded unit of work with one accountable agent/team, inputs, outputs, dependencies, tool permissions, evidence requirements, and stop conditions.

## Lifecycle
Idea → Clarification → Draft Plan → User Review → Approved Mission → Decomposition → Scheduled → Running → Awaiting Input/Approval → Verification → Completed / Partially Completed / Failed / Cancelled → Archived.

Drafts and simulations are not approved missions. Approval is explicit, scoped, recorded, and revocable.

## Work package contract
- Stable ID and version.
- Objective and out-of-scope actions.
- Dependencies and required artifacts.
- Agent/tool allowlist and permission ceiling.
- Resource/cost/time budgets.
- Data classification and allowed destinations.
- Preconditions, acceptance criteria, and verification method.
- Retry, timeout, checkpoint, cancellation, and compensation policy.
- Evidence and audit correlation.

## Scheduling
Use dependency-aware scheduling with resource limits, priority, fairness, and user attention constraints. Prevent oversubscription on low-memory hardware. Pause or reduce concurrency under pressure.

## Completion
A task is complete only when acceptance criteria are evaluated against actual outputs. Report verified, failed, skipped, and unverified criteria separately. Do not equate agent self-report with independent verification.
