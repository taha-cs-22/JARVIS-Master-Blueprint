# JVC-00 Central Citadel — Detailed Building Capability Blueprints

**Status:** APPROVED DESIGN. **Implementation authorization:** None.  
**Canonical district:** JVC-00. **Canonical building IDs:** JVC-00-B01 through JVC-00-B07.

## District contract
The Central Citadel is the coordination and trust-center projection of JARVIS. It presents runtime/session status, orchestration, identity, policy, approvals, audit, and cross-district navigation. It does not replace the runtime or protected governance services.

## JVC-00-B01 — Core Chamber
**Purpose:** Present JARVIS's unified runtime state and current conversational focus.  
**Facilities:** Runtime status projection, active session summary, health signals, provider state, resource overview, connection state.  
**Inputs:** Authoritative runtime read models and health events.  
**Outputs:** User-facing system overview and navigation intents.  
**Controls:** No direct state mutation; stale data is labeled. No fake telemetry.  
**Acceptance:** Reconnect-safe, freshness visible, no duplicate runtime, Hidden mode respected.

## JVC-00-B02 — Orchestration Plaza
**Purpose:** Visualize mission decomposition, work packages, dependencies, agent assignments, and progress.  
**Facilities:** Mission graph, work-package queue, dependency map, blocker panel, approval-wait state, verification status.  
**Controls:** It visualizes scheduler state; cannot dispatch work or bypass approval. User commands become typed intents.  
**Acceptance:** Every node links to a real work-package record; partial/blocked states remain explicit.

## JVC-00-B03 — Identity Atrium
**Purpose:** Present principal, session, and enrolled-device identity context.  
**Facilities:** Session identity, device list, trust state, authentication events, access-review shortcuts.  
**Controls:** Secrets and private keys never displayed. Device trust changes are protected workflows.  
**Acceptance:** Revoked/untrusted device is visibly denied and cannot inherit session authority.

## JVC-00-B04 — Policy Hall
**Purpose:** Explain policy decisions and active restrictions.  
**Facilities:** Policy version, applicable rules, denial reason catalog, scope summary, policy change proposals.  
**Controls:** Read-only projection of policy service. No editing authoritative policy from city UI.  
**Acceptance:** Decisions are reproducible and show rule/source/version.

## JVC-00-B05 — Approval Forum
**Purpose:** Human review of consequential action requests.  
**Facilities:** Approval inbox, full scope/target/destination/budget details, expiry, diff, risk and rollback summary.  
**Controls:** Approval binds to exact action. Requester/approver separation, expiry and revocation enforced by approval service.  
**Acceptance:** Scope mutation invalidates approval; denial is recorded; no action begins before approval.

## JVC-00-B06 — Audit Archive
**Purpose:** Search and review attributable system events.  
**Facilities:** Correlation timeline, event filters, integrity status, export request, incident links.  
**Controls:** Audit records are append-only through protected writer. UI cannot rewrite history.  
**Acceptance:** Integrity failure is visible; export is scoped and redacted.

## JVC-00-B07 — Nexus Concourse
**Purpose:** Connect districts, specialist worlds, missions, devices, and knowledge routes.  
**Facilities:** Cross-district navigation, search, breadcrumbs, world gateways, mission routes.  
**Controls:** Navigation is not authorization. Access checks occur at destination.  
**Acceptance:** Unsupported route fails safely; accessibility alternatives exist; no hidden-mode auto-open.

## Global invariant
Central Citadel coordinates presentation and navigation. The runtime owns operational state; policy and approval services own authority; audit owns immutable records.
