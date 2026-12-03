# Dataset and Reference Catalog Governance

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

Every entry declares stable ID, title, creator/provider, source URI, version/date, license/terms, consent/legal basis, data class, geographic/language scope, known bias, collection method, checksum, retention, access scope, permitted use, and review date.

Dataset classes: public licensed; public terms-restricted; user-owned; synthetic; consented human data; confidential/restricted. Public availability does not imply unrestricted use.

Keep training/reference material separate from held-out evaluation data. Prevent leakage; use negative controls and adversarial cases. Version datasets and task definitions independently. Keep labels/evaluator access appropriately restricted.

Collect only required data. Audio, personal, confidential, and security incident data require explicit scope/consent and strict retention. Never upload sensitive fixtures to external benchmark services.

Acceptance: license/consent verified; source/version/checksum recorded; split integrity tested; bias/limitations documented; access/retention enforced; deletion/refresh procedures defined.
