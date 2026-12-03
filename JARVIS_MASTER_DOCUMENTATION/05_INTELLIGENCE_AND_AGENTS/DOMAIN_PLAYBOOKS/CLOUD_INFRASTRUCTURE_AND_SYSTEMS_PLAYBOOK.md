# Cloud, Infrastructure and Systems Engineering Playbook

**Status:** APPROVED DESIGN SCOPE. **Implementation authorization:** None.

## Competency map
Windows and Linux internals; processes/services; scheduling; networking; DNS/TLS; HTTP/IPC; storage/filesystems; virtualization; containers; sandboxing; IAM; secrets; infrastructure as code; CI/CD; observability; backups; disaster recovery; capacity; cost; supply-chain security.

## Progressive learning path
1. OS fundamentals: process lifecycle, users, permissions, services, logs, filesystem, resource accounting.
2. Networking: loopback vs LAN/WAN, DNS, TLS, HTTP, proxies, firewall concepts, egress.
3. Runtime architecture: background services, single-instance locks, IPC, health checks, graceful shutdown, startup recovery.
4. Data services: local database, indexes, backup, restore, migrations, retention.
5. Isolation: disposable VMs/containers, process sandboxing, filesystem/network restrictions, cleanup verification.
6. Delivery: reproducible builds, CI pipeline, configuration, secrets, updates, rollback.
7. Reliability: SLOs, failure injection, outage handling, capacity and cost analysis.
8. Hybrid architecture: provider boundaries, data residency, latency, egress policy, vendor exit strategy.

## Lab ladder
- Windows after-logon background task and duplicate-process prevention.
- Authenticated local IPC with replay/timeout tests.
- Local database backup and restore in a disposable directory.
- Worker sandbox with explicit filesystem allowlist.
- Simulated provider outage and graceful degradation.
- Resource scheduler under CPU/RAM/disk pressure.
- Update rollback and recovery rehearsal.
- End-to-end runtime reliability review.

## Operational design rules
Prefer local services and loopback interfaces by default. Bind only required interfaces. Network egress is denied unless explicitly registered. Credentials stay in protected stores. Never make machine-wide changes without approval. Keep disk headroom and stop on low-space thresholds. Do not claim backup success until restore verification passes.

## Evaluation
Least privilege; process isolation; reliability; observability; recovery time; data integrity; egress control; cost; reproducibility; operational simplicity.

## Acceptance
A second operator can reproduce the environment; health and logs explain failures; backup restores; rollback works; secrets remain protected; resource ceilings are respected. Cloud resources, paid services, public exposure, DNS/firewall changes, and persistent host configuration require separate approval.
