# Local Infrastructure Architecture

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

Local runtime should own session/task state, policy integration, agent orchestration, audit, and local data access. Desktop UI is an attachable client. Use OS-protected credentials and per-user storage ACLs. Bind local APIs to named pipes or loopback with authentication; never expose control endpoints to LAN by default.

Separate ephemeral cache, durable records, artifacts, audit, and derived indexes. Local operation must remain useful when external providers are unavailable, while clearly disabling dependent capabilities. Resource limits and disk-space guards prevent JARVIS from exhausting the host.
