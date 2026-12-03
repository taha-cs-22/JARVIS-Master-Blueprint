# Windows Runtime and Background Services

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

Approved startup: per-user Scheduled Task after logon, no pre-logon requirement, accepted 20-second delay. Runtime starts in background; UI does not auto-open. Local wake/voice becomes available after login.

Use least-privilege user context, explicit executable path, controlled working directory, predictable environment, single-instance guard, health check, restart policy with backoff, and clear disable/uninstall behavior. Avoid SYSTEM/admin service unless a separately approved requirement proves it necessary.

Runtime and UI lifecycle remain independent. Updates must not create duplicate tasks/processes or silently alter startup policy.
