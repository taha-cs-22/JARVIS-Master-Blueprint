# Cybersecurity and Defensive Security Playbook

**Status:** APPROVED DESIGN SCOPE. **Implementation authorization:** None.

## Mission and boundaries
Build defensive security competence for owned devices, codebases, and explicitly authorized environments. No unauthorized intrusion, exploitation, persistence, credential theft, stealth, evasion, or third-party targeting.

## Competency map
Networking and DNS; Windows/Linux fundamentals; identity and access; secure configuration; web/API security; application security; cryptography fundamentals; threat modeling; vulnerability management; endpoint telemetry; incident response; backup/recovery; cloud security; secure software supply chain.

## Learning sequence
Foundations → asset inventory → threat modeling → secure configuration → local seeded vulnerability labs → defensive monitoring → incident tabletop → recovery drill → architecture review capstone.

## Labs
Use disposable VMs/containers and synthetic fixtures. Include intentionally vulnerable local applications, seeded logs, benign persistence simulations, mock network captures, and recovery snapshots. No live target without a separate written scope and approval.

## Tools and evidence
Tool catalog records exact version, license, permissions, network behavior, data handling, and resource use. Findings require reproducible evidence, affected asset/version, scope reference, confidence, false-positive analysis, and remediation.

## Projects
Home-lab hardening plan; secure Windows baseline; local web-app threat model; log triage report; backup restore rehearsal; secure CI/CD review; incident response tabletop.

## Evaluation
Correct asset/scope identification; safe handling; detection precision; evidence quality; reproducibility; remediation correctness; recovery verification; uncertainty calibration. Passing a lab does not authorize real-world testing.
