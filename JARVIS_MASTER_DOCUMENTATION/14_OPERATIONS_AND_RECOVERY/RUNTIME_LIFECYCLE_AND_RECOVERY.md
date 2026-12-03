# Runtime Lifecycle and Recovery

**Status:** APPROVED DESIGN  
**Provenance:** Newly authored from approved runtime startup decisions.  
**Implementation authorization:** None.

## Startup
Approved direction: per-user startup after logon through a Scheduled Task. No pre-logon runtime requirement. Background service starts automatically after login; a 20-second delay is accepted. Voice/local wake-word availability begins after login. Desktop UI does not open automatically.

## Runtime/UI separation
Runtime owns session, task, agent, and event state. Desktop UI attaches to an existing runtime, reconnects after UI restart, and must not create duplicate runtime processes or divergent state. Hidden mode leaves runtime and wake-word available without visible UI.

## Health and degraded states
Expose readiness for voice, model gateway, memory backend, event transport, audit, and resource scheduler. Distinguish unavailable, degraded, disabled, not configured, and healthy. Never fabricate readiness.

## Recovery
Use checkpoints, idempotent operations, durable task state, bounded retry, cancellation, and reconciliation. On startup, detect interrupted missions and classify them as resumable, needs-review, interrupted, or terminal. Never blindly replay an uncertain external action.

## Backup and restore
Define scope, encryption, integrity verification, retention, restore drills, and user consent for data migration. Recovery must preserve audit continuity and avoid restoring revoked credentials or stale approvals.
