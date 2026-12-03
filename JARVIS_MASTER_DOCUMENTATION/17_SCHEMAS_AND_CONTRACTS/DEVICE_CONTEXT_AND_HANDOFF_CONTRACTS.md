# Device, Context and Handoff Contracts

**Status:** APPROVED DESIGN — conceptual contract. **Implementation authorization:** None.

Device record: ID; owner principal; display name; enrollment method; trust level; capabilities; software version; key reference; last seen; revocation state; data scope; offline support; accessibility features.

Context package: ID; originating session/mission; minimal summary; current state; artifact references; allowed scope; sensitivity; provenance; expiry; source/destination device; user confirmation; integrity hash.

Handoff: authenticate destination → verify enrollment/trust → negotiate capabilities → minimize context → classify data → issue short-lived package → acknowledge receipt → revalidate policy before actions → expire or revoke.

No credentials or reusable approval tokens in context packages. Handoff does not grant tool access. Unknown/revoked devices receive no sensitive context. Offline drafts cannot replay expired approvals.

Acceptance: device loss/revocation, package tampering, expiry, capability mismatch, offline conflict, and sensitive-data leakage tests.
