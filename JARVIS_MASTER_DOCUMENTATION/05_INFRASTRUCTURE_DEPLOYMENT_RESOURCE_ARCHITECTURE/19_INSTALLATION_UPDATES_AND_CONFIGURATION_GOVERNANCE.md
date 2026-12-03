# Installation, Updates and Configuration Governance

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

## Installation principles
Minimize privileges; separate binaries from user data; verify package/source integrity; record exact version; preserve rollback; avoid unnecessary background services; expose startup and microphone settings clearly.

## Configuration domains
Identity/persona presentation; voice/wake/audio; runtime lifecycle; provider/model policy; memory/data; agent/tool capabilities; resource budgets; desktop/visual modes; integrations; security/audit; retention/backup. Sensitive values are stored in OS-protected secret storage, not plain configuration or source.

## Change process
Draft configuration diff → classify risk → validate schema → estimate impact → approval if consequential → apply atomically where possible → verify health → audit → rollback on failure. Configuration affecting policy, permissions, providers, data destinations, or startup requires explicit approval.

## Update lifecycle
Discover update → verify origin/signature/hash → review release notes/dependencies → backup current state → stage update → compatibility/migration checks → user approval → apply → health/acceptance → retain rollback package. No silent auto-update that changes behavior or permissions.

## Acceptance
Install/uninstall, user data preservation, config migration, invalid config, rollback, signature failure, disk pressure, and least-privilege tests.
