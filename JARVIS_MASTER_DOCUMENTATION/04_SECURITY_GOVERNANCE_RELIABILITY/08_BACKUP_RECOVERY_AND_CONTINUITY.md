# Backup, Recovery and Continuity

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

Define backup scope for authoritative data, artifacts, configuration, audit, and indexes. Exclude credentials unless a separately reviewed secure backup path is approved. Encrypt, integrity-check, version, and retention-limit backups. Store recovery keys separately.

Recovery objectives (RPO/RTO) must be measured and set by user priorities; do not invent targets. Test restore in an isolated environment. Restore must preserve audit chain, schema compatibility, and revocation state. Never restore stale approvals, revoked credentials, or expired device trust.

Continuity plan covers disk pressure, corrupted database, runtime crash, provider outage, device loss, update rollback, and interrupted mission. Reconcile side effects before resuming work.
