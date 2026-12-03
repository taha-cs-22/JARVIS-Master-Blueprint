# Cloud, Infrastructure and Systems Tool Catalog

**Status:** Candidate inventory only. No deployment or installation authorization.

| Area | Candidate tools | Evaluation and acceptance gate |
|---|---|---|
| Containers | Docker, Podman | Daemon privilege, isolation, filesystem mounts, network policy |
| Infrastructure as code | OpenTofu, Terraform | State encryption, plan review, cost guard, provider lock |
| Configuration | Ansible | Dry-run, inventory allowlist, privilege boundaries |
| Metrics | Prometheus | Scrape scope, retention, cardinality, resource use |
| Dashboards | Grafana | Authentication, data exposure, access control |
| Logs | Loki | Redaction, retention, disk pressure |
| Telemetry | OpenTelemetry | Minimal payloads, trace IDs, sensitive-field filtering |
| Proxy | Caddy, Traefik | Bind addresses, TLS, admin endpoint isolation |
| Backup | Restic, Borg | Key custody, encryption, restore tests |
| Object storage | MinIO | Credentials, network exposure, disk and backup |
| Process lifecycle | Windows Task Scheduler, systemd | Least privilege, startup, restart, shutdown behavior |
| Network diagnostics | OS-native tools, Wireshark | Capture authorization, sensitive traffic handling |
| Local database | SQLite, PostgreSQL | Migration, backup, concurrency, resource profile |

## Required review
Record exact version, license, dependency chain, advisories, privilege model, default bind addresses, network egress, data persistence, upgrade path, recovery, target OS support, and CPU/RAM/disk use.

## Hard boundaries
Start with local disposable infrastructure. No cloud resources, paid services, public ingress, firewall/DNS changes, machine-wide installs, or persistent host configuration without explicit approval. An infrastructure plan is not permission to provision.
