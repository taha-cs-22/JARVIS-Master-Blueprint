# Cloud, Infrastructure and Systems Engineering Playbook

**Status:** APPROVED DESIGN SCOPE. **Implementation authorization:** None.

## Competency map
Operating systems; Windows services and Task Scheduler; Linux; networking; DNS/TLS; storage; virtualization; containers; process isolation; secrets; IAM; infrastructure as code; CI/CD; observability; backups; disaster recovery; cost and capacity.

## Learning sequence
Local process/service → local API and IPC → storage/backup → isolated VM/container → CI pipeline → deployment simulation → monitoring → restore drill → hybrid architecture assessment.

## Lab rules
Use local or disposable infrastructure. No cloud resources, paid services, external exposure, DNS changes, firewall changes, or persistent host configuration without explicit approval.

## Projects
Windows background runtime lifecycle; secure local IPC; backup/restore automation in a sandbox; resource scheduler; service health dashboard; simulated provider outage recovery.

## Evaluation
Least privilege, reproducibility, reliability, recovery time, data integrity, observability, cost awareness, network exposure, and operational simplicity.

## Acceptance
A second operator can reproduce setup and restore; secrets remain protected; failure modes are documented; cleanup is verified.
