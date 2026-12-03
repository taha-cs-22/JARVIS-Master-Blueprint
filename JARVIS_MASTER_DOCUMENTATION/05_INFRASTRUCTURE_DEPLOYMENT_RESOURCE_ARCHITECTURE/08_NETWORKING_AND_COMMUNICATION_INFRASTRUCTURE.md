# Networking and Communication Infrastructure

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

Default local-only communication for desktop/runtime. Prefer named pipes or authenticated loopback. No LAN listener unless separately approved and secured. TLS for external endpoints; validate certificates and hostnames; restrict redirect behavior; enforce timeouts, request size, rate limits, and destination allowlists.

Separate user-facing internet access from tool-worker network access. DNS and proxy settings are part of the threat model. Record external service identity and data-egress decisions without logging sensitive payloads. Network failure must produce explicit degraded states, not silent fallback to unknown endpoints.
