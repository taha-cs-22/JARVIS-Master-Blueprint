# Defensive Cybersecurity Tool Catalog

**Status:** Candidate inventory only. No installation or live-target use authorization. Every use requires an owned/local fixture or separately approved written scope.

| Area | Candidate tools | Evaluation and acceptance gate |
|---|---|---|
| Web testing | OWASP ZAP | Local target allowlist, passive mode default, rate caps |
| Static analysis | Semgrep, CodeQL | License, source privacy, rule quality, false positives |
| Dependency scanning | Trivy, Grype | DB freshness, package/container scope |
| SBOM | Syft | Artifact hash, completeness, license metadata |
| Secret scanning | Gitleaks | Private output, no secret reproduction in reports |
| Endpoint visibility | osquery, Wazuh | Privileges, telemetry privacy, resource footprint |
| Network detection | Zeek, Suricata | Capture authorization, retention, network scope |
| File indicators | YARA | Never execute samples; quarantine and parser safety |
| Incident response | Velociraptor | Collection authorization, evidence chain, minimization |
| Vulnerability management | Greenbone/OpenVAS | Owned lab assets, rate limits, safe configuration |
| Windows diagnostics | Event Viewer, Defender logs, Sysmon (candidate) | Host changes require approval; preserve evidence |
| Supply chain | OSV-Scanner, package advisory databases | Version matching and advisory provenance |

## Adoption record
For each tool record exact version, license, maintainer, advisories, privileges, network behavior, telemetry, output sensitivity, safe target class, resource use, and uninstall/rollback.

## Safety
No unauthorized scanning, exploitation, persistence, credential theft, stealth, evasion, destructive action, or third-party targeting. Detection is not proof of compromise. No automatic process termination, quarantine, isolation, deletion, or credential rotation without explicit approval.
