# Mission and Work Package Lifecycle

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

A Mission is a user-approved outcome with scope, objective, owner, constraints, deadline, risk, data class, budget, success criteria, and approval reference. A Work Package is a bounded unit with accountable agent, inputs/outputs, dependencies, tools, evidence, and stop conditions.

Lifecycle: Idea → Clarification → Draft Plan → User Review → Approved Mission → Decomposition → Scheduled → Running → Awaiting Input/Approval → Verification → Completed / Partial / Failed / Cancelled → Archived.

Each package binds stable ID/version, objective/exclusions, dependencies/artifacts, agent/tool allowlist, permission ceiling, budgets, data class/destinations, preconditions, acceptance/verification, retry/timeout/checkpoint/cancellation/compensation, audit correlation. Scheduling is dependency-aware and resource-bounded. Completion requires acceptance checks against actual outputs; distinguish verified, failed, skipped, and unverified criteria.
