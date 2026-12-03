# Hybrid Local/Cloud Architecture

**Status:** APPROVED DESIGN; external use conditional. **Implementation authorization:** None.

Local control plane remains authoritative. Cloud services may provide optional inference or explicitly approved integrations; they never become the policy/approval authority.

Before sending data externally: classify, minimize, redact, determine provider/region/retention, check consent and policy, enforce budget, record the transfer, and provide a user-visible reason. Secrets and restricted security evidence are denied by default. Fallback routing cannot silently send more sensitive data or use a new provider.

Cloud outage must degrade gracefully. No cloud dependency is required for local wake, core session state, approvals, or local records unless separately designed and approved.
