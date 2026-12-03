# ADR-0002 — Background Startup and Single Runtime Ownership

**Status:** Accepted user decision. **Decision class:** Runtime invariant. **Implementation authorization:** Not granted.

## Context
JARVIS should be available after user sign-in without forcing a visible window to open. The Desktop UI must be restartable independently of audio capture, mission execution and durable state.

## Decision
- Use a per-user Windows Scheduled Task triggered after logon.
- No pre-logon runtime requirement.
- Local voice/wake becomes available after user login.
- A 20-second startup delay is accepted.
- Runtime starts in the background; Desktop UI does not auto-open.
- The UI attaches/reconnects to the existing runtime.
- One runtime process/service owns durable runtime state, audio state, scheduling and mission orchestration.

## Alternatives
- Startup-folder launcher: not selected as the approved design.
- Windows service/pre-logon operation: not selected because no pre-logon requirement exists.
- UI-owned runtime: rejected because UI restart/crash could duplicate or terminate durable work.

## Consequences
Use a singleton/ownership guard, authenticated local IPC, health endpoint, reconnect protocol, controlled shutdown and crash recovery. UI close must not be assumed to stop the runtime. Runtime restart must restore only verified state and avoid duplicate jobs.

## Revisit
Reconsider only if the user explicitly adds a pre-logon duty or changes startup/visibility preference. Any such change requires an ADR update and separate implementation approval.
