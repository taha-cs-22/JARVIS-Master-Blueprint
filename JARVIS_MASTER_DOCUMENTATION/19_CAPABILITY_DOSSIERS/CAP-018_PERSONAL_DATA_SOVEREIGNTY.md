# CAP-018 — Personal Data Sovereignty

**Status:** Approved design scope. **Implementation authorization:** None.  
**Owner:** Governance and Data Protection. **Criticality:** Foundational cross-cutting capability.

## Mission and user promise
The user retains meaningful control over personal, project, device, conversation, memory, and derived data. JARVIS must be able to answer: what data exists, where it came from, why it is held, which components/processors can access it, where it may be transferred, how long it remains, and what happens when the user requests export, correction, restriction, or deletion.

## Scope
Includes data inventory and lineage; purpose limitation; consent and connector grants; access review; export; correction; retention; deletion workflows; derived-data accounting; backup/replica handling; processor/subprocessor register; revocation; portability; and auditable user receipts. It does not promise deletion from systems outside JARVIS's control.

## Data inventory model
Every data asset records stable ID, owner/principal, data subject where applicable, source, collection purpose, creation/observation time, storage location, copies/replicas, data class, processing basis/consent, access principals, connected processor, retention rule, deletion status, derived assets, backup status, encryption/key reference, and provenance. Inventory must include embeddings, indexes, caches, summaries, transcripts, exports, and derived profiles where applicable—not only original files.

## Data classes and handling
- Public: no personal or confidential content.
- Internal/project: private working material with scoped project access.
- Personal: user-linked content and preferences.
- Sensitive personal: heightened restriction and minimization; do not infer or retain unnecessarily.
- Credentials/secrets: dedicated secret storage; never expose in ordinary memory or logs.
- Restricted security evidence: isolated, limited access, explicit retention, never placed in general documentation repositories.

Each class defines allowed local processing, cloud transfer, logging, indexing, backup, sharing, retention, and export behavior. Unknown classification defaults to the more restrictive safe handling until classified.

## User operations
1. **Inspect:** show inventory, source, purpose, location, recipients, retention and access.
2. **Export:** produce a consistent manifest and data package with checksums, schema versions, and provenance.
3. **Correct:** record correction and propagate to derived indexes/summaries while preserving required audit history.
4. **Restrict:** suspend future processing/transfers and revoke grants where possible.
5. **Delete:** plan and execute a scoped deletion workflow after explicit confirmation where destructive; enumerate primary, derived, cached, replicated, backup and processor copies.
6. **Revoke:** disconnect a connector/device/provider and invalidate tokens through the relevant authorized service.
7. **Review:** show what cannot be changed or deleted and why.

## Deletion semantics
Distinguish logical deletion, active-store deletion, derived-index rebuild, cache expiry, backup expiry, immutable audit retention, legal/technical hold, and external-processor deletion request. A completion receipt must report each layer separately. Never claim global deletion when backups or third-party copies remain or cannot be verified. Retention schedules must be explicit; do not invent legal retention periods.

## External processing
Before data leaves the local trust boundary, evaluate purpose, data class, destination, provider, region if known, retention/training terms where known, encryption, minimization/redaction, user consent and policy. No silent fallback to another model/provider. If provider terms or transfer status are unknown, disclose uncertainty and fail closed for restricted data.

## Threats and controls
Threats include over-collection, connector overreach, accidental cross-project exposure, prompt injection, unauthorized export, stale grants, forgotten derived data, log leakage, and false deletion claims. Controls include least privilege, purpose-bound tokens, per-connector scopes, local-first defaults, access logs, export review, data-loss prevention, retention jobs with dry-run, and revocation verification.

## Interfaces and dependencies
Consumes identity, data catalog, source registry, policy engine, connector registry, memory/knowledge lineage, storage, encryption/key service, retention scheduler, audit ledger and user request. Emits inventory snapshots, export manifests, deletion plans/receipts, access reports and revocation events. It cannot change its own policy or bypass audit.

## Failure behavior
Unknown identity or scope → deny/clarify. Incomplete inventory → label export/deletion partial. Processor unavailable → mark request pending, not complete. Backup retention outstanding → disclose deadline. Hash mismatch → quarantine export and report. Audit unavailable → stop destructive action.

## Acceptance criteria
Inventory reconciles originals and derived assets; exports are checksummed and restorable; corrections propagate with lineage; deletion receipts distinguish all copies; connector revocation is verified; restricted data never reaches unapproved provider; logs contain no secrets; user can inspect purpose and access; all operations are auditable and reproducible.
