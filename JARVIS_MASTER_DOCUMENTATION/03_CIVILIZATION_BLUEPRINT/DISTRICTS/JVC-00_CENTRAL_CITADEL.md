# JVC-00 — Central Citadel

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

## Purpose
The Citadel is the city's coordination and trust landmark. It visualizes central runtime services but does not create a second orchestrator or policy authority.

## Neighborhoods and facilities
Core Chamber (runtime/session registry); Orchestration Plaza (mission planning projection); Identity Atrium (principal/device identity); Policy Hall (policy snapshots and decision explanations); Approval Forum (human approval queue); Audit Archive (immutable audit views); Nexus Concourse (service discovery and event routing).

## Responsibilities
Expose the active runtime state; show mission and agent relationships; coordinate service discovery; surface approval requirements; provide audit navigation; display health and resource summaries. The authoritative services remain in the runtime/control plane.

## Interfaces
Consumes RuntimeStatus, MissionReadModel, AgentRegistry, PolicyDecision, ApprovalRecord, AuditEvent, ResourceSnapshot. Emits only navigation and user commands to the runtime; no direct writes to domain stores.

## Trust and failure behavior
If identity, policy, approval, or audit services are unavailable, consequential actions fail closed. The city may display degraded state but must never imply that a disabled control is active.

## Acceptance
Single source of truth; no direct execution from city scene; audit-linked approvals; accurate degraded state; no fabricated metrics.
