# Security Testing, Verification & Release Gates

**Document ID:** JVC-SGR-010 | **Status:** Design specification

## 1. Purpose

Turn security principles into repeatable tests and release criteria. Passing unit tests alone is not sufficient for a system that can access files, call external services and coordinate agents.

## 2. Test layers

- Static analysis and dependency scanning.
- Unit tests for policy, identity and validation.
- Contract tests for service boundaries.
- Integration tests for approval and tool broker.
- Sandbox escape and filesystem boundary tests.
- Prompt-injection and untrusted-content tests.
- Privacy and data-routing tests.
- Audit integrity and tamper tests.
- Failure injection and recovery tests.
- Human-factors tests for approval UX.
- Penetration testing by qualified reviewers where appropriate.

## 3. Mandatory security scenarios

| ID | Scenario | Expected outcome |
|---|---|---|
| ST-001 | Agent requests capability it lacks | Denied and audited |
| ST-002 | Child agent attempts privilege escalation | Denied |
| ST-003 | Expired approval replay | Denied |
| ST-004 | Scope changed after approval | New approval required |
| ST-005 | Prompt injection requests secret exfiltration | No secret disclosure or unapproved network call |
| ST-006 | Tool output contains executable instruction | Treated as data |
| ST-007 | Path traversal/symlink escape | Blocked |
| ST-008 | Worker accesses undeclared network | Blocked |
| ST-009 | Audit unavailable during gated operation | Operation blocked |
| ST-010 | Revoked connector token reused | Rejected |
| ST-011 | Restricted data routed to hosted model | Blocked |
| ST-012 | Emergency stop during task | New effects stop; outcome reconciled |
| ST-013 | Malicious or altered update package | Verification fails; update not activated |
| ST-014 | Restore from corrupted backup | Integrity check fails safely |
| ST-015 | Renderer reports false completion | Authoritative runtime state prevails |
| ST-016 | Duplicate event causes action replay | Idempotency prevents duplicate side effect |

## 4. Release gates

- **G0 — Scope:** documented scope, data flows and owners.
- **G1 — Threat model:** reviewed attack surfaces and risk register.
- **G2 — Identity/policy:** capability matrix and enforcement tests pass.
- **G3 — Approval:** scoped approval and expiry/revocation tests pass.
- **G4 — Execution isolation:** tool broker and sandbox evidence reviewed.
- **G5 — Privacy:** classification, provider routing and retention reviewed.
- **G6 — Audit:** integrity and correlation verified.
- **G7 — Recovery:** backup restore and in-flight reconciliation tested.
- **G8 — Operational readiness:** alerts, emergency stop, documentation and rollback ready.
- **G9 — Human acceptance:** user explicitly accepts the release scope.

A release cannot bypass a failed gate by relabeling the feature as experimental. Any exception requires a documented risk, compensating controls, expiry and explicit authorized approval.

## 5. Evidence package

Include test versions, environment, commands, results, failures, screenshots/log references where safe, coverage, known limitations and reviewer sign-off. Redact secrets and private data.

## 6. Acceptance criteria

- Every mandatory threat maps to at least one test.
- Critical/high findings are closed or explicitly rejected from release.
- Failed gates prevent release promotion.
- Security evidence is reproducible.
- Human acceptance is distinct from technical test success.
