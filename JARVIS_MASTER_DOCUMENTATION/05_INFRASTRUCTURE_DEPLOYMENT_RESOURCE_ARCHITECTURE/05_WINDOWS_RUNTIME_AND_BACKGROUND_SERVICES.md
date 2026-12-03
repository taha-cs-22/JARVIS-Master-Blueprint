# Windows Runtime & Background Services
**Document ID:** JAR-INF-WINDOWS-006

## 1. Purpose
Specify how JARVIS behaves as a Windows desktop product with a persistent background runtime and independently managed user interfaces.

## 2. Runtime domains
- **WIN-DOM-01 Core Runtime:** identity/session coordination, local policy client, event journal, supervisor.
- **WIN-DOM-02 User Session Runtime:** audio device access, user-specific integrations, desktop notifications.
- **WIN-DOM-03 Presentation Process:** Energy Core and desktop operations UI.
- **WIN-DOM-04 Worker Processes:** isolated task execution with constrained capabilities.
- **WIN-DOM-05 Optional Local Services:** databases, model runtimes, speech engines, indexing.
The final mapping to Windows Service, scheduled task, startup app, or user-session process is TBD pending privilege and audio-session testing.

## 3. Startup behavior
The approved behavior is automatic startup in the background without opening a window. Startup MUST be staged:
1. verify installation and configuration;
2. start minimal supervisor and local event journal;
3. load policy and capability registry;
4. initialize local wake-word subsystem if enabled;
5. start optional services according to profile and resource admission;
6. expose readiness status;
7. do not launch visible UI unless user settings or interaction requests it.

Wake-word detection remains local. Microphone permission, device selection, and mute state must be respected. If the OS blocks audio access, JARVIS reports the capability as unavailable rather than implying it is listening.

## 4. Normative requirements
- **WIN-REQ-001 MUST:** UI lifecycle MUST be independent of core runtime lifecycle.
- **WIN-REQ-002 MUST:** hidden mode MUST hide presentation without stopping permitted background functions.
- **WIN-REQ-003 MUST:** startup MUST not silently elevate privileges.
- **WIN-REQ-004 MUST:** runtime components MUST use least-privilege identities and scoped IPC.
- **WIN-REQ-005 MUST:** shutdown MUST drain or checkpoint tasks and preserve audit state.
- **WIN-REQ-006 MUST:** crash restart MUST use bounded retry/backoff and detect crash loops.
- **WIN-REQ-007 MUST:** microphone use MUST follow explicit OS permissions and visible user controls.
- **WIN-REQ-008 SHOULD:** startup SHOULD be staged to reduce boot impact.
- **WIN-REQ-009 SHOULD:** optional services SHOULD be stopped when unused and resource pressure is high.

## 5. IPC and process boundaries
Use authenticated local IPC with versioned schemas, caller identity, request deadline, and capability token. Named pipes, local sockets, RPC, or another mechanism are candidates; final selection requires security and reliability tests. UI clients are read-mostly and submit intents through governed APIs; they cannot directly invoke privileged tools.

## 6. Service state model
`Installed → Configured → Starting → Ready → Degraded → Stopping → Stopped`; exceptional: `Failed`, `Disabled`, `Quarantined`. Startup dependency failures must produce explicit degraded status. A renderer restart must not restart the core unless a declared dependency truly requires it.

## 7. Failure modes
- Service manager unavailable: use documented recovery path; do not silently install an alternate privileged mechanism.
- User logs out: session-bound audio/UI functions stop safely; machine/user-level core behavior follows the approved deployment profile.
- Sleep/resume: revalidate devices, network, leases, and timers; do not assume old handles remain valid.
- Crash loop: stop automatic restarts after a bounded threshold and require diagnosis.
- Update pending: do not replace active binaries mid-operation; stage update and request a safe restart window.

## 8. Security and privacy
Service account choice, startup persistence, microphone access, local IPC ACLs, firewall behavior, and privilege elevation are security decisions requiring review. Logs must not record raw audio by default. Diagnostic audio capture, if ever supported, requires explicit opt-in and a separate retention policy.

## 9. Acceptance criteria
- **WIN-ACC-001:** background startup occurs without opening a window.
- **WIN-ACC-002:** closing the UI leaves core runtime health unchanged.
- **WIN-ACC-003:** hidden mode preserves local wake-word operation when OS permissions allow.
- **WIN-ACC-004:** no silent privilege elevation occurs.
- **WIN-ACC-005:** logout, sleep/resume, crash, and update scenarios recover safely.
- **WIN-ACC-006:** crash loops are bounded and visible.

## 10. Open decisions
Windows service versus user-session process topology; service manager; audio capture ownership; packaging format; IPC mechanism; auto-start registration; update orchestration; support matrix for Windows 10/11. The latest user machine report says Windows 10 Pro 22H2, but OS support policy and exact build must be verified before implementation.
