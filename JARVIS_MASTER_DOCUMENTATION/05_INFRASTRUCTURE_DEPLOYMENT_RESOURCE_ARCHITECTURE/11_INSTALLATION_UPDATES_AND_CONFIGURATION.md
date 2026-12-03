# Installation, Updates and Configuration

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

Installation should be per-user and reversible. Configuration is schema-validated, versioned, documented, and separated from secrets. Defaults are conservative. Updates require artifact provenance, integrity/signature verification, compatibility checks, backup where needed, rollback, and user-visible release notes.

Do not auto-install dependencies or change system settings without explicit approval. Startup task creation, firewall changes, Sandbox enablement, service registration, and driver/runtime installs are privileged or consequential operations.

Uninstall must explain retained user data and provide explicit export/delete choices.
