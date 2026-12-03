# JARVIS Runtime Architecture — Current Decision and Implementation Addendum

**Status:** APPROVED DESIGN integration addendum. **Provenance:** Newly authored using later approved decisions; complements Batch 08 source architecture. **Implementation authorization:** None.

## 1. Relationship to the Batch 08 baseline
The Batch 08 `JARVIS_Runtime_Architecture_v1.0.md` remains the historical proposed architecture. This addendum records later decisions and implementation constraints. Where the original says UD-03 remains open, the later approved decision below supersedes that open item.

## 2. Current startup decision — UD-03 Option A
- Runtime starts per user after interactive logon using a Scheduled Task.
- Pre-logon runtime is not required.
- A 20-second startup delay is accepted.
- Runtime starts in the background and does not open the Desktop UI.
- Local wake-word and voice availability begin after logon/runtime readiness.
- Runtime remains alive when Desktop closes.
- Desktop reopening attaches to the existing runtime; it must not create another state owner.
- A Windows Service is not selected for the current scope. Reconsider only if a genuine pre-logon requirement is introduced and approved.

This is an accepted design decision, not permission to modify host startup settings or install a task.

## 3. Runtime ownership
The runtime owns durable session, conversation, mission, work-package, agent, event, and recovery state. Desktop, City and Idea Workspace are clients/read models. Voice is an input/output adapter. Worker processes are bounded execution contexts.

Logical boundaries may share one process initially, but must retain explicit contracts so future process separation does not require a domain rewrite.

## 4. Control-plane ordering
Every consequential action must follow:
1. Authenticate principal and device/session.
2. Resolve exact target, scope, data class and action.
3. Evaluate policy and exclusions.
4. Validate current, unexpired, scope-bound human approval.
5. Reserve resource/cost budget.
6. Execute through the action gate and bounded adapter.
7. Record audit, evidence, result and side effects.
8. Reconcile state before retry or completion.

Missing identity, policy, approval, budget or audit fails closed.

## 5. Runtime and UI lifecycle
Runtime states: Stopped, Starting, Recovering, Ready, Degraded, Draining, Stopping, Failed. Desktop states are independent: Closed, Connecting, Attached, Disconnected, Reconnecting. UI closure never implies runtime shutdown. A second runtime launch attaches to or conflicts with the existing instance; it does not create duplicate state.

## 6. Recovery and idempotency
Persist enough state to reconcile in-flight work. Use idempotency keys for commands. After crash, distinguish:
- not started;
- started but no side effect confirmed;
- side effect confirmed;
- outcome uncertain;
- partially completed;
- completed and verified.

Never blindly replay an external or non-idempotent operation after timeout. Query/reconcile first; request human review if outcome cannot be established.

## 7. Resource behavior
Prioritize voice and interaction responsiveness. Bound worker concurrency, queue depth, memory, model tokens/API cost, background indexing, disk and rendering. Under pressure pause/defer nonurgent work and reduce visual fidelity. Do not weaken security, audit or approval to save resources.

## 8. Security and privacy
Local IPC is a trust boundary. Bind to the intended user/session, authenticate peers, version schemas, cap message sizes and enforce backpressure. No unauthenticated network listener by default. Secrets remain outside prompts, traces and agent-visible files. Audio/transcripts and memory follow the data-classification matrix.

## 9. Required acceptance evidence
Test after-logon startup, 20-second delay, no auto-open UI, local wake readiness, singleton behavior, UI close/reopen, crash recovery, repeated crash/backoff, logout/shutdown, storage failure, provider outage, resource pressure, cancellation, audit continuity and no duplicate side effects. Evidence must come from the actual target Windows installation.

## 10. Related current documents
- `12_IMPLEMENTATION_ROADMAP/INFRASTRUCTURE_AND_RUNTIME_READINESS_GATES.md`
- `12_IMPLEMENTATION_ROADMAP/MASTER_DEPENDENCY_AND_DELIVERY_SEQUENCE.md`
- `03_TECHNICAL_DATA_ARCHITECTURE/21_LOGICAL_API_OPERATION_AND_EVENT_CATALOG.md`
- `16_DIAGRAMS/SEQUENCE_AND_DATA_FLOW_CATALOG.md`
- `00_START_HERE/OPENCODE_FIRST_RUN_CHECKLIST.md`
- ADRs covering runtime startup and governance.

## 11. Non-authorization
This addendum does not authorize Scheduled Task registration, process changes, Sandbox reboot, service installation, deployment, external access, spending or permission changes.
