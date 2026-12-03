# Runtime Lifecycle and Recovery

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

Approved startup direction: per-user Scheduled Task after logon; no pre-logon requirement; background runtime starts after login with accepted 20-second delay; voice/wake begins after login; UI does not auto-open.

Runtime owns session/task/agent/event state. Desktop attaches/reconnects without spawning duplicate runtime or divergent state. Hidden mode preserves runtime and wake-word without visible UI.

Health distinguishes healthy, degraded, unavailable, disabled, not configured. Never fabricate readiness. Use checkpoints, idempotency, durable state, bounded retries, cancellation, reconciliation. Interrupted work is resumable, needs-review, interrupted, or terminal; never blindly replay uncertain external action.

Backups require encryption, integrity verification, retention, restore drills, and consent for migration. Restore must not resurrect revoked credentials or stale approvals.
