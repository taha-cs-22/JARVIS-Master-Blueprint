# Governance, Security and Approval Model — Phase 07

**Status:** Approved design invariants. **Implementation authorization:** None.

## 1. Trust zones
User/OS; JARVIS runtime; UI client; isolated agent worker; tool adapter; local data store; external provider; connector/device; simulation environment. Each boundary has identity, policy, data classification, least privilege, audit and failure behavior.

## 2. Action classification
Read-only local; read-only external; draft/write local; external write; destructive local; destructive external; credential/security change; install/deploy/spend. Risk class determines review, approval, isolation and verification requirements. Unknown action defaults to deny or clarification.

## 3. Approval contract
Approval includes user principal, proposal version/hash, operation, target, scope, environment, data class, tools/agents, external destinations, resource/cost ceiling, validity and revocation. Revalidate at execution. Material change invalidates approval.

## 4. Execution controls
Central action gate; short-lived scoped credentials; tool allowlists; worker isolation; path/network restrictions; timeouts; cancellation; idempotency; output validation; audit correlation and independent review. No framework-level bypass.

## 5. Data handling
Local-first; classify/minimize/redact before transfer; disclose provider/destination and known retention/training terms; no silent fallback. Secrets stay in protected storage and never enter prompts, source, logs or documentation.

## 6. Audit and emergency
Record proposal, approval, policy decision, dispatch, tool/agent actions, resource usage, artifacts, verification and outcome. Emergency stop/cancel is available within safe limits and cannot silently approve a new action.

## 7. Stop conditions
Policy/audit unavailable; identity mismatch; approval expired/changed; unknown destination; unplanned cost; data classification missing; isolation failure; secret exposure; security incident; or locked ADR conflict.

## 8. Acceptance
Prove deny-by-default, approval binding, revocation, least privilege, data egress, audit integrity, isolation and safe degraded behavior.
