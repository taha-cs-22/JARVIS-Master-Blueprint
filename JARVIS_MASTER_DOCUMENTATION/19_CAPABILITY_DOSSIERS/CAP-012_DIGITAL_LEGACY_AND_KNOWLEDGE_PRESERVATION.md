# CAP-012 — Digital Legacy and Knowledge Preservation

**Status:** Approved design. **Implementation authorization:** None.  
**Owner:** Knowledge Preservation and Data Sovereignty. **Dependencies:** Evidence Provenance, storage, encryption, lifecycle, identity and user-directed export.

## Mission
Preserve user-approved knowledge, project histories, decisions, artifacts and institutional context so they remain understandable, portable and recoverable over time. Preservation is user-directed; it is not an unrestricted archive of every conversation or personal signal.

## Preservation scope
Selected project records, approved decisions/ADRs, source artifacts, learning notes, research dossiers, provenance graphs, schemas, mission outcomes, lessons learned and user-authored knowledge. Exclude secrets, unnecessary sensitive data and material whose license or ownership prohibits retention.

## Preservation package
Include manifest, stable IDs, formats, schema versions, timestamps/time zones, provenance, licenses, access classification, checksums, relationships, dependencies, export instructions and integrity report. Prefer open documented formats where practical. Include migration notes for proprietary formats.

## Lifecycle
Select → classify → curate → resolve ownership/license → redact → package → checksum/sign → store redundantly → verify periodically → migrate formats → export or delete under user control. Immutable history and correction records must preserve provenance without freezing errors as current truth.

## Integrity and recoverability
Use checksums and periodic fixity checks. Backups must be encrypted and restore-tested. A successful backup job is not proof of recoverability. Preserve schema readers and migration documentation. Distinguish source originals from derived summaries and generated interpretations.

## User rights and governance
User chooses what to preserve, share, export or delete. Access inheritance is not automatic. A legacy export does not grant another person account access or authority. Any posthumous/third-party release model requires a separate explicit user decision and legal/privacy design; do not infer recipients or permissions.

## Acceptance
Portable export, checksums, restore verification, provenance preservation, license compliance, access controls, format migration and user-directed deletion accounting.
