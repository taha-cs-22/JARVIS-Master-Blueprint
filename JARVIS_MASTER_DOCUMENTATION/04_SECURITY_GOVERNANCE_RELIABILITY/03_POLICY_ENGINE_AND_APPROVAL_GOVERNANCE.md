# Policy Engine and Approval Governance

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

Policy is deterministic, versioned, testable, and independent from LLM output. It evaluates principal, action, target, data class, environment, time, budget, risk, approval, and explicit exclusions.

Approval binds to exact action scope and expires. Material change to target, tool, data destination, cost, privilege, or outcome requires renewed approval. Approval UI must explain what will happen, what will not happen, and how to cancel/revoke.

Suggest is current mode. Preparation may produce drafts/work packages but cannot execute. Execution occurs only through a separate action gate. The gate rechecks policy and approval at the moment of action; approval service alone does not execute. If policy or audit unavailable, fail closed.

Policy changes require proposal, independent review, explicit owner approval, versioning, regression tests, and rollback. No agent or meta-architecture can self-approve.
