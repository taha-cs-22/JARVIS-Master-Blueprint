# JVC-00 Central Citadel — Building Capability Blueprints

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

All buildings are logical capability groupings. Directors coordinate/report only; actual authority remains in runtime services.

## B-00-01 Core Chamber
**Owner:** Runtime Supervisor. **Mission:** authoritative runtime/session state. Capabilities: singleton status, session registry, health, startup/reconnect, graceful shutdown. Inputs: process health and session events. Outputs: RuntimeStatus read model. Data: process IDs, versions, timestamps, session references; no secrets. Controls: authenticated local IPC; no UI direct process control. Failure: stale/unavailable state shown as degraded; no duplicate runtime. Acceptance: singleton, reconnect, crash/restart reconciliation.

## B-00-02 Orchestration Plaza
**Owner:** Intelligence Orchestrator. **Mission:** visualize mission decomposition and dependencies. Capabilities: mission graph, work-package map, blockers, dependency state, proposal history. Inputs: approved mission records and scheduler events. Outputs: read-only mission projection. Controls: proposals via runtime commands; cannot dispatch directly. Failure: stale projection marked with last update. Acceptance: graph matches authoritative state; no execution from visualization.

## B-00-03 Identity Atrium
**Owner:** Identity Service. **Mission:** explain principals, devices, and agent identities. Capabilities: principal lookup, device enrollment, agent identity, trust level, revocation. Inputs: identity/device/agent registries. Outputs: identity read model and audit links. Controls: sensitive attributes hidden by default; no self-enrollment. Acceptance: revoked identities denied; least-privilege views; audit.

## B-00-04 Policy Hall
**Owner:** Policy Engine. **Mission:** explain policy decisions and active constraints. Capabilities: action classification, scope/exclusion explanation, policy version, denial reasons. Inputs: policy snapshots and decisions. Outputs: explanation view, not policy mutation. Controls: changes require reviewed proposal and approval. Acceptance: every allow/deny is explainable and version-linked.

## B-00-05 Approval Forum
**Owner:** Approval Service. **Mission:** human review of exact consequential actions. Capabilities: pending requests, scope diff, target/data/tool/budget display, approve/deny/revoke, expiry. Inputs: approval requests and risk metadata. Outputs: verified approval or denial event. Controls: human owner approves; requester cannot approve; ambiguity denies. Acceptance: expiry, revocation, mismatch, replay, audit.

## B-00-06 Audit Archive
**Owner:** Audit Ledger. **Mission:** inspect integrity-protected action/decision history. Capabilities: search/filter, chain verification, permitted export, evidence references. Inputs: append-only audit events. Outputs: read-only views and integrity reports. Controls: no silent edits/deletes; redact sensitive values. Acceptance: tamper detection, redaction, export scope, chain verification.
