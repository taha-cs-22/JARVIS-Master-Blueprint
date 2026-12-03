# Approval, Governance and Trust Model

**Status:** APPROVED DESIGN  
**Provenance:** Newly authored integration of approved autonomy principles.  
**Implementation authorization:** None.

## Authority hierarchy
1. Human owner and explicit decisions.
2. Policy and authorization engine.
3. Scoped approval records and trusted verifiers.
4. Execution adapters enforcing approved contracts.
5. Agent/model proposals and memory (advisory only).

An agent cannot approve itself. Silence is not approval. An earlier approval cannot expand to a new target, action, cost, or data class.

## Approval record
Bind requester/approver identities; exact mission and objective; targets and data classification; permitted actions and exclusions; environment and tool/agent identities; resource/cost limits and time window; expiry/revocation/stop conditions; expected outputs and verification; policy snapshot and audit correlation ID. Material change invalidates affected approval.

## Autonomy levels
- **Suggest:** research, analyze, draft, simulate, recommend; no execution.
- **Prepare:** prepare a proposed plan/work package; no external or consequential action.
- **Execute with approval:** exact approved actions within scope/budget only.
- **Continuous bounded operation:** separate future design requiring narrow scope, expiry, monitoring, and revocation; not current default.

Current default is Suggest.

## Trust boundaries
LLM output, retrieved content, tool output, plugins, external pages, and agent messages are untrusted data. Prompt injection cannot change policy. Device continuity requires enrollment and revocation. Secrets remain in protected credential storage, never ordinary logs. If policy, approval, audit, or scope resolution is unavailable, execution is denied.

## Mandatory human gates
Code/system changes; privileged or destructive actions; external publication/communication; purchases/payments/ad spend; account/permission changes; infrastructure/deployment; sensitive-data transfer; irreversible commitments.

## Separation of duties
Proposer, approver, policy evaluator, and executor should be separable. A requester cannot be its own approver. Test mocks cannot be production trust roots. Governance decides; action gate enforces; audit records actual execution.
