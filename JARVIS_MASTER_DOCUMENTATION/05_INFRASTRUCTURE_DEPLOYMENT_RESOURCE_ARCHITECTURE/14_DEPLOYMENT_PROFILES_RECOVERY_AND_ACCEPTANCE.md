# Deployment Profiles, Recovery and Acceptance — Detailed Specification

**Status:** Approved planning profiles. No profile is deployed or authorized by this document.

## 1. Profiles
- **Minimal Local:** background runtime, local wake/audio pipeline where available, core conversation, local records, essential governance and audit.
- **Standard Personal:** Desktop UI, approved provider gateway, bounded specialist agents, project/memory services, City/Idea Workspace with adaptive visuals.
- **Expanded Research:** optional larger indexing, domain labs, simulation and benchmark execution under explicit resource budgets.
- **Isolated Lab:** disposable workspaces, synthetic fixtures, restricted network, no production credentials and explicit teardown.

Profiles are logical capability bundles, not separate infrastructure products or mandatory deployments.

## 2. Profile descriptor
Required OS/runtime version; services and dependencies; startup mode; UI behavior; identity and permission scopes; model/provider choices; data classes; network/egress; storage; backup; CPU/RAM/disk budget; enabled/disabled capabilities; health checks; rollback; and acceptance evidence.

## 3. Recovery objectives
Define Recovery Point Objective and Recovery Time Objective per critical data/service only after measurement and user approval. Do not invent numerical targets. Separate runtime process recovery, durable state recovery, data restore, provider reconnection and UI reconnect.

## 4. Recovery lifecycle
Detect failure → preserve diagnostics → classify impact → stop unsafe retries → restore from verified checkpoint/backup → validate schema and integrity → re-establish identity/policy/audit → resume only safe idempotent work → reconcile external effects → report. A successful process restart is not proof of data correctness.

## 5. Acceptance matrix
Test clean startup/shutdown; logon startup delay and no UI auto-open; UI attach/reconnect; duplicate runtime prevention; provider outage; local/offline degradation; disk pressure; memory pressure; worker crash; event replay; corrupted state; backup restore; update rollback; permission revocation; audit continuity; and cancellation under load.

## 6. Release gate
Every profile needs documented prerequisites, exact configuration, security review, data-flow map, resource measurements, recovery evidence, acceptance results and rollback. Installation, deployment, provider activation and OS changes require separate explicit approval.
