# Cloud, Infrastructure and Systems Tool Catalog

**Status:** Candidate only; no deployment authorization.

| Area | Candidates | Use / gate |
|---|---|---|
| Containers | Docker, Podman | Isolation; daemon/privilege/storage/network review |
| IaC | OpenTofu, Terraform | Infrastructure definitions; cloud cost/state protection |
| Configuration | Ansible | Repeatable config; allowlist and dry-run |
| Metrics | Prometheus | Collection; retention/resource sizing |
| Dashboards | Grafana | Views; authentication/data exposure |
| Logs | Loki | Logs; redaction/retention |
| Telemetry | OpenTelemetry | Traces/metrics/logs; minimal payloads |
| Proxy | Caddy, Traefik | Routing; bind/TLS review |
| Backup | Restic, Borg | Encrypted backups; restore/key custody |
| Object storage | MinIO | Local storage; disk/credential/network review |
| Lifecycle | Windows Task Scheduler, systemd | Service supervision; least privilege |

No cloud resource, public ingress, firewall/DNS change, paid service, or persistent host configuration without explicit approval. Start with local disposable environments.
