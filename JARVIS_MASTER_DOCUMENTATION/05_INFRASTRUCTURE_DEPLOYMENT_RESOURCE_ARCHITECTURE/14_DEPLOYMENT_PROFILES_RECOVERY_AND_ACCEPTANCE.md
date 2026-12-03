# Deployment Profiles, Recovery and Acceptance

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

Profiles: Minimal Local (runtime, voice, local records); Standard Personal (desktop, approved providers, bounded agents); Expanded Research (optional heavier indexing/simulation); Isolated Lab (sandboxed experiments). Profiles are planning categories, not deployed configurations.

Each profile defines prerequisites, services, permissions, resource budget, data-egress rules, backup, recovery, and disabled capabilities. Acceptance tests include clean startup/shutdown, UI reconnect, provider outage, disk pressure, worker crash, restore, update rollback, permission revocation, and no duplicate runtime.

Profile activation and infrastructure changes require explicit user approval.
