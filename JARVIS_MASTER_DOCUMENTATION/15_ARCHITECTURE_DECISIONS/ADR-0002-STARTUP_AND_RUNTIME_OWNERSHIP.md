# ADR-0002 — Background Startup and Runtime Ownership

**Status:** ACCEPTED USER DECISION. **Implementation authorization:** None.

## Context
JARVIS must be continuously available after user sign-in without forcing the desktop window to open or creating duplicate runtimes.

## Decision
Use a per-user Scheduled Task triggered after logon. No pre-logon runtime requirement. Local voice/wake begins after login. A 20-second startup delay is accepted. Runtime starts in background; UI remains closed until requested.

## Consequences
Runtime and UI have independent lifecycles. UI attaches/reconnects to the existing runtime. A singleton guard is mandatory. Startup failure must be observable without launching multiple instances.

## Revisit
Only if the user explicitly adds a pre-logon requirement or changes startup preference.
