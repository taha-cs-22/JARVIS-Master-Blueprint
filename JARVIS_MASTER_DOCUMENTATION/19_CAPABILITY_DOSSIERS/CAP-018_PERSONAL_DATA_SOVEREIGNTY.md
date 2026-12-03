# CAP-018 — Personal Data Sovereignty

**Status:** APPROVED DESIGN. **Implementation authorization:** None. **Primary owner:** Governance/Data Protection.

## Purpose
Give the user transparent control over personal/project data: inventory, access, purpose, transfer, correction, export, retention, deletion and connector revocation.

## Interfaces
Consumes data inventory, source registry, connector grants, retention policy and authenticated user requests. Produces access/export/correction/restriction/deletion workflows and auditable receipts.

## Data classes
Public, internal/project, personal, sensitive personal, credentials/secrets, restricted security evidence. Each class has allowed storage, processing, transfer, retention and access rules.

## Governance
Data minimization and purpose limitation by default. External provider transfer requires destination and data-class review. Deletion semantics distinguish primary data, derived indexes, backups, immutable audit and third-party copies. Report limits honestly.

## Resource model
Export size, encryption, indexing rebuild, retention storage and processor-request tracking.

## Failures
Identity uncertain → deny; scope ambiguous → clarify; backup not expired → report retained; external processor unresponsive → report pending/unverifiable.

## Acceptance
Inventory accuracy, least privilege, export integrity, correction propagation, deletion accounting, connector revocation and audit receipt.
