# Data Sovereignty Operations and Retention Runbook

**Status:** APPROVED DESIGN baseline. **Implementation authorization:** None.

## 1. User controls
The user can inspect the data inventory, see which service holds each category, review active connectors/grants, export selected scopes, correct supported records, revoke future access, request retention review, and request deletion where legally/technically possible.

## 2. Request lifecycle
Submitted → identity verification → scope resolution → impact analysis → approval (where required) → dry-run → execution → verification → audit receipt → completion/partial/failure. A request must identify affected primary stores, caches, search indexes, embeddings, external memory, logs, backups, exports, and downstream processors.

## 3. Deletion semantics
Distinguish logical deletion, active-store purge, index/embedding rebuild, backup expiry, external processor request, and legal hold. Never promise instantaneous universal erasure if immutable audit or backup retention applies. Report exactly what was deleted, retained, pending expiry, or unavailable.

## 4. Export
Create a manifest with scope, file list, schema versions, content hashes, timestamps, redactions, and exclusions. Encrypt sensitive exports; destination is explicitly selected and access-scoped. Verify archive integrity before reporting success.

## 5. Connector revocation
Revoke grant, invalidate tokens where supported, stop new sync, record final sync watermark, queue permitted local cleanup, and report residual copies outside JARVIS control. Revocation does not retroactively recall data already delivered.

## 6. Acceptance
Test partial export, corrupted package, expired destination, denied scope, revoked connector, legal hold, cache purge, backup retention, duplicate request, and audit failure. Every user-facing result must distinguish complete, partial, blocked, and unverifiable outcomes.
