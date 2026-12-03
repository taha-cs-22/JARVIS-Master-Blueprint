# ADR-0015 — Local Development and Documentation Repository Boundary

**Status:** Partially superseded by later explicit user authorization. **Implementation authorization:** Source-code publishing/CI remains unauthorized.  
**Historical source:** JARVIS-ADR-020.

## Context
The original workflow was local-only: no Git initialization/remotes/push/CI/pre-commit without separate approval. Later, the user explicitly created and authorized a private GitHub repository for cumulative JARVIS documentation.

## Current decision
- Private `taha-cs-22/JARVIS-Master-Blueprint` is authorized as the documentation source of truth.
- Authorization covers documentation, manifests, changelogs, indexes, traceability and design artifacts.
- It does not authorize pushing DODAIOS/JARVIS source code, source-code remotes, CI/CD, public releases, deployment or modifying local repositories.
- Keep source implementation workflow local unless separately authorized.
- Do not upload incident evidence, malware samples, credentials, secrets or personal data.

## Consequences
Maintain documentation commits/provenance. Documentation authorization and implementation authorization remain separate.

## Revisit
Source-code push, CI setup, public release or deployment requires a separate explicit user decision.
