# Identity, Access and Capability Model

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

## Principals
Human owner; enrolled device; runtime; desktop client; voice subsystem; agent; tool adapter; external provider; integration identity. Every principal has stable ID, type, issuer, lifecycle, and trust status.

## Capabilities
A capability grant binds principal, action class, resource scope, data class, constraints, expiry, revocation handle, policy version, and audit correlation. Grants are task-scoped and least-privilege. Child agents receive narrower grants, never inherited unrestricted authority.

## Device trust
Enrollment requires explicit user action and proof of local possession. Store device identity securely; support revoke, rotate, lost-device recovery, and session termination. Context continuity is denied for unknown or revoked devices.

## Access decisions
Resolve principal → authenticate → normalize target → classify data/action → evaluate policy → validate approval → issue bounded permit → action gate revalidates at use time → audit outcome. Any missing or ambiguous input denies.
