# Approval, Governance and Trust Model

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

Authority: human owner → policy/authorization → scoped approval and trusted verifier → execution adapter. Agents/models/memory are advisory. Agent cannot approve itself; silence is not approval; approvals cannot expand to new target/action/cost/data class.

Approval binds identities, exact mission/objective, targets/data class, permitted actions/exclusions, environment/tools/agents, resource limits/time, expiry/revocation/stop conditions, expected outputs/verification, policy snapshot, audit ID. Material changes require renewed approval.

Suggest is current default. Prepare creates proposed work packages but does not execute. Execute-with-approval permits only exact approved scope. Continuous bounded operation is future design, not current mode.

LLM output, retrieved content, tools, plugins, external pages, and agent messages are untrusted. Prompt injection cannot alter policy. Device continuity requires enrollment/revocation. Secrets stay in protected storage. If policy, approval, scope, or audit is unavailable, deny execution. Human approval mandatory for code/system changes, privileged/destructive actions, external communication/publication, spending, account/permission changes, deployment, sensitive-data transfer, and irreversible commitments.
