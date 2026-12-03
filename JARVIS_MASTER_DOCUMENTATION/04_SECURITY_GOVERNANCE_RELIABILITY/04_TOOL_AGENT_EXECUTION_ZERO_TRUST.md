# Tool and Agent Execution — Zero Trust

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

Treat every tool, agent, model response, plugin, and external result as untrusted. Each action is a typed request with principal, target, action, data class, scope, budget, approval, expiry, and idempotency key.

The action gate validates schema, identity, policy, target resolution, approval freshness, tool allowlist, environment, budget, and audit availability. Tool adapters independently constrain filesystem/network/process access. Worker isolation is required for untrusted or high-risk tools.

No shell command, browser action, file write, deployment, or external communication is executed directly from model-generated text. Translate proposals into structured intents and enforce them. Cancellation and revocation propagate to workers; uncertain outcomes require reconciliation before retry.
