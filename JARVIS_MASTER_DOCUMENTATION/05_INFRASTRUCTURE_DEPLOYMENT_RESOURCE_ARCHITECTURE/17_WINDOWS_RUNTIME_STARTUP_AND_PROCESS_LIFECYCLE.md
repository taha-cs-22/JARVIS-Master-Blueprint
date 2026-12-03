# Windows Runtime Startup and Process Lifecycle

**Status:** APPROVED DESIGN DECISION. **Implementation authorization:** None.

## Approved startup profile
Per-user Scheduled Task triggered after user logon. No pre-logon runtime requirement. Accepted startup delay: 20 seconds. Runtime launches in background without opening the Desktop UI. Local wake/voice begins after login when the runtime and microphone permissions are ready.

## Process ownership
One Runtime Supervisor owns process lifecycle and singleton enforcement. Desktop is an attachable client. Voice components may be isolated workers but share the runtime's session/policy authority. Agent workers are child/managed processes with explicit lifecycle and resource ceilings.

## Startup sequence
Logon trigger → delay → validate user profile/config → acquire singleton lock → initialize protected local IPC → load policy/identity/audit → initialize storage and resource guard → start core runtime → initialize local wake pipeline → mark readiness → await Desktop connection. Failure in policy/audit/identity blocks consequential execution.

## UI lifecycle
UI launch attaches to existing runtime. UI close/hide does not terminate runtime. UI crash/reopen preserves session state. Duplicate UI windows are managed separately from runtime singleton. "Show work" opens City projection but does not start another runtime.

## Shutdown/restart
Explicit shutdown reports active work and consequences. Stop accepting new tasks → request worker cancellation/checkpoint → persist state → flush audit → stop voice/audio → release IPC/lock. Forced termination is an exceptional recovery path with reconciliation on next startup.

## Acceptance
Logon startup, 20-second delay, no auto-open UI, singleton, duplicate launch, UI reconnect, crash recovery, microphone permission denial, audit/policy unavailable, and orderly shutdown.
