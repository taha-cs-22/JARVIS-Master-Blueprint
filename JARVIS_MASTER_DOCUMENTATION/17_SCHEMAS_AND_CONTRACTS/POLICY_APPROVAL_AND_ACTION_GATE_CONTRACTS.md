# Policy, Approval and Action-Gate Contracts

**Status:** APPROVED DESIGN — conceptual contract. **Implementation authorization:** None.

Policy decision: decision ID; principal; requested action; target locator; scope snapshot; data classification; policy version; allow/deny; reason codes; constraints; required approval; resource requirements; timestamp; expiry.

Human approval: approval ID; approving human; requester; exact action and target; permitted data sources/destinations; allowed tool/operation; resource ceiling; expiry; revocation state; policy snapshot; rationale; audit reference.

Action request: request ID; actor; action type; target; normalized parameters; input references; idempotency key; approval reference; budget reservation; correlation ID.

Action-gate sequence: authenticate → classify action → resolve target → validate exclusions/scope → check current policy → verify independent human approval → reserve budget → check freshness/revocation → execute through adapter → verify outcome → emit audit.

Deny when approval is missing, expired, ambiguous, mismatched, revoked, or stale; target unknown; scope mismatched; policy/audit unavailable; budget exceeded; action prohibited; or untrusted data attempts to alter authority.

Approval is specific, time-bounded, revocable, non-transferable by default, and cannot be inferred from conversational enthusiasm. Requesting agent cannot approve its own action.
