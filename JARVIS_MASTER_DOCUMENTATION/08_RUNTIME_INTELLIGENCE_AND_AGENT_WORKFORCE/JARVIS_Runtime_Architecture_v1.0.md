# JARVIS Runtime Architecture v1.0

**Status:** APPROVED DESIGN target. **Implementation authorization:** None.

## 1. Runtime authority
The background Runtime is the single authoritative owner of session, conversation, mission, work-package, agent, event, task and recovery state. Desktop, voice and City are clients/adapters/read models. Worker processes execute bounded work but never become state authorities.

## 2. Process model
- **JARVIS Runtime Host:** process lifecycle, dependency composition, event loop, durable state coordination, health and shutdown.
- **Conversation Service:** dialogue/session state, turn management, context assembly.
- **Control Plane Adapter:** identity, policy, approval, action gate and audit integration.
- **Model Gateway:** provider selection, request normalization, budget and fallback.
- **Scheduler/Worker Supervisor:** bounded workers, concurrency, cancellation and resource accounting.
- **Voice Adapter:** local wake, audio capture, STT/TTS and device routing.
- **Desktop Client:** attachable presentation, settings, notifications, Idea Workspace and City projection.
- **Persistence Adapters:** authoritative records, event history, artifacts and derived indexes.

These are logical boundaries; they may share a process in an early implementation if contracts and failure isolation remain explicit.

## 3. Startup decision
Approved target: per-user Scheduled Task after Windows logon; no pre-logon runtime requirement; accepted 20-second delay. Runtime starts in the background and must not open a window. Local wake and voice become available after login and runtime readiness. A single-instance lock prevents duplicate runtime processes. Startup configuration must be per-user and reversible.

## 4. Runtime state machine
Stopped → Starting → Recovering → Ready → Degraded → ShuttingDown → Stopped. Fatal initialization failure transitions to Failed/Stopped and emits a diagnostic record. Recovery reconciles durable state before new work is dispatched. UI attach/reconnect never creates a second runtime.

## 5. Desktop lifecycle
The user may open or close the Desktop independently. Closing the UI does not stop the Runtime. Reopening attaches to the existing session/runtime and retrieves a scoped read model. Hidden mode means no visible UI; the runtime and local wake path continue only as configured. No UI auto-open on startup or presentation change.

## 6. IPC and authentication
Local IPC uses authenticated principal/session context, request IDs, correlation IDs, schema versions, deadlines, bounded message sizes and explicit operation classes. Loopback is not inherently trusted. Sensitive commands are revalidated by the control plane. IPC failure cannot silently downgrade to unauthenticated local calls.

## 7. Durable state and recovery
Persist state transitions needed to reconcile missions, approvals, agent work, tool invocations, events and artifacts. Record idempotency keys for retriable operations. On restart, identify interrupted work, query external side effects where safe, mark uncertain outcomes, and require review before retrying non-idempotent actions.

## 8. Security and governance
Runtime validates identity, scope, policy, approval, budget and audit before action. Model outputs and tool results are untrusted. Missing identity/policy/approval/audit fails closed for restricted actions. Agent permissions are bounded by work-package scope. No self-approval or policy mutation.

## 9. Resource behavior
Reserve headroom for Windows, voice, runtime and desktop responsiveness. Limit worker concurrency, memory, queue depth, token/API cost, storage and background indexing. Under pressure, pause nonurgent work and reduce visual effects; do not silently weaken security or send sensitive work to another provider.

## 10. Failure modes
- Runtime crash: recover durable state, prevent duplicate execution.
- Model provider outage: report; use only an approved data-compatible fallback.
- Worker crash: reconcile partial artifacts and mark task interrupted.
- IPC disconnect: UI reconnects to same runtime; no new state owner.
- Storage failure: stop writes and restricted actions; preserve diagnostic evidence.
- Audit/policy unavailable: deny consequential action.
- Device loss: retain runtime session; revalidate handoff.

## 11. Acceptance
Singleton startup; 20-second after-logon behavior; no auto-open UI; voice starts only after runtime readiness; UI attach/reconnect; UI close leaves runtime alive; Hidden mode; process crash recovery; cancellation; audit continuity; disk/RAM pressure; provider outage; no duplicate tool execution; exact tests and environment reported.
