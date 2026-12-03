# Secrets, Credentials and Supply Chain

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

Secrets are stored in an OS-protected credential facility or a reviewed secret manager, never in source, ordinary config, logs, prompts, events, screenshots, diagnostics, or documentation. Use references/handles, least scope, rotation, expiry, and revocation. Mask all UI display.

Dependency intake requires package identity/version/hash, license, maintainer/ownership, release provenance, transitive dependency review, vulnerability status, install scripts, network behavior, and update policy. Lock versions and verify integrity where practical.

Build and update artifacts must be traceable to source and signing identity. Separate development/test credentials from real accounts. Secret scanning is a guardrail, not proof of absence.
