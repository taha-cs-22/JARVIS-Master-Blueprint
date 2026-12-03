# Installation, Updates and Configuration — Detailed Governance

**Status:** Approved design. **Implementation authorization:** None.

## 1. Installation principles
Prefer per-user installation and reversible setup. Do not require administrator privileges unless a clearly justified capability needs them and the user separately approves. Keep runtime, Desktop UI, user data, configuration, logs and caches in clearly defined locations with migration/export support.

## 2. Configuration model
Configuration is schema-validated, versioned, typed and documented. Separate non-secret preferences from credentials. Use conservative defaults and explicit states for unset, inherited, disabled and invalid. Never silently rewrite a user's configuration. Migrations are previewable, backed up and reversible where possible.

## 3. Secrets
Store credentials in an OS-protected secret store or approved secret manager. Never place secrets in source files, plain-text config, prompts, logs, crash dumps or documentation. Rotate/revoke only through explicit authorized workflow.

## 4. Update package trust
An update artifact records source, version, release notes, checksum, signature/publisher, build provenance, dependency changes, data migrations, compatibility and rollback. Verify integrity before installation. Unknown or invalid signatures block update.

## 5. Update lifecycle
Discover → present release notes and impact → verify artifact → check compatibility → backup affected state → obtain approval for consequential update → stage → install → health checks → commit update or rollback → record audit. Security-critical update policy still remains under user-configured approval.

## 6. Startup and OS changes
Scheduled Task creation/change, machine-wide service registration, firewall/DNS changes, Sandbox enablement, driver/runtime installation and system policy modifications are consequential. No automatic install or OS configuration change without explicit approval.

## 7. Uninstall and portability
Explain what user data, logs, caches, credentials and backups remain. Provide export and deletion choices. Revoke service credentials and startup entries only within the approved uninstall scope. Preserve user files by default unless deletion is explicitly selected.

## 8. Acceptance
Clean per-user install, config schema validation, safe migration, signature/hash verification, rollback, startup ownership, no secret leakage, documented retained data and reversible uninstall.
