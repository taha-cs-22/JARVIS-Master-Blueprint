# Phase 07 Governance, Security and Approval

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

Third-party components are untrusted execution/data boundaries. They receive only task-scoped inputs and least-privilege capabilities. All tool calls pass through JARVIS policy, approval, action gate, and audit. No framework-level “autonomy” setting can override Suggest mode.

External data transfer, package installation, service deployment, credential access, file-system access, and network access each require explicit policy and approval. Review license obligations, telemetry, update behavior, and incident response. If a candidate requires disabling safeguards or broadening permissions, reject it.
