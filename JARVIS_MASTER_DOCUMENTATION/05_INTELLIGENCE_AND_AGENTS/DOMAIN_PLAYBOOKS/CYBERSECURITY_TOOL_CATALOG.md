# Defensive Cybersecurity Tool Catalog

**Status:** Candidate only; no installation/use authorization. Verify versions, licenses, advisories, scope, and platform fit before adoption.

| Area | Candidates | Purpose / gate |
|---|---|---|
| Web testing | OWASP ZAP | Owned/local apps; passive mode default and explicit target allowlist |
| Static analysis | Semgrep, CodeQL | Source review; license, privacy and repo scope |
| Dependency scanning | Trivy, Grype | Dependency/container vulnerabilities; DB freshness |
| SBOM | Syft | Software bill of materials; artifact integrity |
| Secret scanning | Gitleaks | Detect exposed credentials; findings remain private |
| Endpoint visibility | osquery, Wazuh | Defensive telemetry; privacy/privilege/resource review |
| Network detection | Zeek, Suricata | Authorized local network monitoring; capture scope/retention |
| File indicators | YARA | Defensive matching; never execute samples |
| Incident response | Velociraptor | Authorized collection; evidence preservation |
| Vulnerability management | Greenbone/OpenVAS | Owned lab assets only; safe rate limits |

No unauthorized scanning, exploitation, persistence, credential theft, or third-party targeting. Detection is not proof of compromise. No automatic deletion, quarantine, isolation, or credential rotation without approval.
