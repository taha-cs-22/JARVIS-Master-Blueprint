# Core Runtime and Process Model

**Status:** APPROVED DESIGN. **Provenance:** Newly authored target specification. **Implementation authorization:** None.

## Processes
- **JARVIS Runtime:** authoritative session, mission, agent, event, policy integration and task state.
- **Desktop Experience:** presentation client; may connect/reconnect but must not own duplicate mission state.
- **Voice Capture/Playback:** isolated adapter boundary for microphone, wake-word, STT and TTS; can be disabled independently.
- **Worker processes:** optional isolated execution for untrusted/heavy tools; spawned only by approved runtime actions.
- **External provider endpoints:** network dependencies, not trusted runtime components.

This is a logical decomposition. Consolidate processes on constrained hardware where isolation requirements allow; do not fragment into microservices without measured need.

## Startup and lifecycle
Per-user Scheduled Task after logon; 20-second delay accepted; no pre-logon duty. Runtime starts in background; UI does not auto-open. Startup is idempotent and uses a single-instance lock/endpoint. UI reconnect does not spawn another runtime.

## Runtime states
STOPPED → STARTING → READY / DEGRADED → STOPPING → STOPPED. Unexpected exit becomes CRASHED/RECOVERY_REQUIRED. State transitions are persisted where necessary and audited.

## IPC security
Bind to loopback or local named pipe with restrictive per-user ACL. Authenticate local client identity; validate message schema, size, version, replay/idempotency, and request authorization. Never expose an unauthenticated control port to LAN.

## Shutdown/recovery
Graceful shutdown stops accepting new missions, checkpoints safe work, signals cancellation, closes providers, flushes audit, and releases locks. On restart, reconcile in-flight actions before retry. Unknown outcome is not equivalent to failure.
