# ADR-0015 — Local Development and Documentation Repository Boundary

**Status:** Partially superseded by later explicit user authorization.  
**Decision owner:** User.  
**Historical source:** JARVIS-ADR-020 (Batch 01).  
**Implementation authorization:** Documentation repository changes only; source-code publishing, CI/CD and deployment remain unauthorized.  
**Scope:** Separation of the local implementation workspace from the private documentation repository.

## 1. Context

The original operating rule was local-only: do not initialize Git, configure remotes, push source code, establish CI or publish implementation artifacts without separate approval. Later, the user explicitly created and authorized a private GitHub repository to hold the cumulative JARVIS Master Blueprint documentation.

The later authorization changes only the documentation-hosting boundary. It does not silently authorize moving implementation code, security evidence, credentials or operational data into GitHub.

## 2. Current decision

### 2.1 Authorized documentation repository

The private repository `taha-cs-22/JARVIS-Master-Blueprint` is the canonical hosted location for approved JARVIS design documentation and its supporting documentation artifacts.

Authorized content classes include:
- Product vision, requirements and architecture specifications.
- City, district, building and capability design documents.
- ADRs, decision registers and requirement traceability.
- Schemas, diagrams, acceptance criteria and implementation planning.
- Documentation manifests, changelogs, source crosswalks and validation reports.
- Documentation-only commits and draft pull requests for review.

### 2.2 Local implementation workspace remains separate

The local DODAIOS/JARVIS source workspace remains the implementation workspace. This ADR does not authorize:
- Pushing source code, binaries, build outputs, local configuration or runtime data.
- Adding a source-code remote or mirroring the local implementation repository.
- Enabling CI/CD, GitHub Actions, package publishing, release automation or deployment.
- Publishing installers, model weights, datasets, credentials or user data.
- Modifying local source repositories, host configuration or runtime as part of documentation work.

Any of these requires a separate explicit decision defining repository, content, scope, access and operational consequences.

## 3. Data and security exclusions

Never place the following in the documentation repository:
- Passwords, API keys, tokens, private keys, recovery codes or session material.
- Host incident evidence, malware samples, quarantined files or forensic exports.
- Personal records, private conversations or sensitive user data not explicitly approved for publication.
- Proprietary third-party content or datasets without documented rights.
- Unreviewed machine-generated output that may contain secrets or unsupported claims.

Before a documentation commit, review changed files for secrets, private paths, host identifiers, unintended source code and sensitive evidence. Use synthetic examples in schemas and reports where possible.

## 4. Documentation change governance

- Work on a dedicated documentation branch when changes require review.
- Preserve canonical file names, stable IDs, provenance, changelog and manifest consistency.
- Keep a draft PR open for human review when the change set is material.
- Do not merge, publish publicly or create a release without explicit user authorization.
- Do not represent a draft document as approved implementation or an operational result.
- Keep source archives in their designated private Library unless the user separately requests repository copies.
- Record unresolved source conflicts in the Open Decisions Register; never silently rewrite historical decisions.

## 5. Authority boundary

Repository write access authorizes only the documented repository operations within the approved documentation scope. It does not grant authority to:
- Execute code on the user's machine.
- Change system security, accounts, permissions or secrets.
- Approve a technology, paid service, external data transfer or deployment.
- Resume P3 or Windows Sandbox after a separate host-security incident.
- Merge a draft PR or declare final release.

Documentation approval, repository access and implementation approval are separate authorization classes.

## 6. Consequences

**Benefits:** cumulative, reviewable design history and a shared canonical reference without moving the implementation workspace or host evidence.

**Costs:** duplicate navigation between local source and hosted documentation; disciplined provenance and change review are required.

**Risks:** accidental secret/evidence publication, branch drift and confusion between design and implementation. These are mitigated by content exclusions, branch/PR review, manifests and explicit approval boundaries.

## 7. Acceptance criteria

- The repository remains private unless separately authorized otherwise.
- Documentation changes are traceable to approved design scope and have consistent manifests/changelogs.
- No source-code, runtime, host forensic, secret or personal-data material is included.
- Local implementation remains separate and unchanged by documentation operations.
- Draft PRs remain unmerged until explicit review/approval.
- No CI/CD, public release, deployment or external service activation is implied.

## 8. Revisit conditions

Revisit only when the user explicitly requests a change to repository visibility, source-code hosting, CI/CD, release automation, deployment or archive mirroring. Record the exact authorization and exclusions before any such change.

## 9. Related documents

- `00_START_HERE/DOCUMENTATION_RULES.md`
- `00_START_HERE/OPENCODE_IMPLEMENTATION_CONTRACT.md`
- `00_START_HERE/OPENCODE_MASTER_HANDOFF.md`
- `90_SOURCE_ARCHIVES/SOURCE_ARCHIVE_REGISTER.md`
- `FINAL_VALIDATION/OPEN_DECISIONS_REGISTER.md`
