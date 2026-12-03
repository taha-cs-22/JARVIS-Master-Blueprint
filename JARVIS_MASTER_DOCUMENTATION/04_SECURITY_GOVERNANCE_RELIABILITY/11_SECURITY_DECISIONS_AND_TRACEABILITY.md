# Security Decisions, Traceability & Open Questions

**Document ID:** JVC-SGR-011 | **Status:** Decision register

## 1. Purpose

Maintain a traceable link between approved product principles, security requirements, components, controls, tests and decisions.

## 2. Core requirements

| Requirement ID | Requirement | Primary owner | Verification |
|---|---|---|---|
| SEC-001 | Every actor has an authenticated principal | Identity Service | ST-001 |
| SEC-002 | Least-privilege capabilities are scoped | Policy Engine | ST-001/002 |
| SEC-003 | Delegation cannot elevate authority | Agent Runtime | ST-002 |
| SEC-004 | Consequential actions require scoped approval | Approval Engine | ST-003/004 |
| SEC-005 | Tools execute only through broker | Tool Broker | Integration test |
| SEC-006 | External content is untrusted | Intelligence/Knowledge | ST-005/006 |
| SEC-007 | Secrets stay outside prompts and logs | Secrets Broker | Secret scanning |
| SEC-008 | Data classification controls routing | Policy/Model Gateway | ST-011 |
| SEC-009 | Audit records are tamper-evident | Audit Ledger | ST-009 |
| SEC-010 | Emergency stop is independent of UI | Supervisor | ST-012 |
| SEC-011 | Recovery reconciles side effects | Recovery Service | ST-014 |
| SEC-012 | Updates are integrity-verified | Update Service | ST-013 |
| SEC-013 | Retention/deletion covers derived data | Data Governance | Privacy tests |
| SEC-014 | Simulation cannot mutate production by default | Simulation Boundary | Integration test |

## 3. Architecture decision register

- **ADR-SEC-001:** centralized logical policy decision with distributed enforcement points.
- **ADR-SEC-002:** Tool Broker is mandatory for side-effecting operations.
- **ADR-SEC-003:** approval is action-scoped, expiring and non-transferable.
- **ADR-SEC-004:** local wake-word detection; capture state and retention separately governed.
- **ADR-SEC-005:** memory remains advisory and cannot authorize.
- **ADR-SEC-006:** emergency controls operate independently of the renderer.
- **ADR-SEC-007:** audit is append-only logically; technical tamper-evidence method remains TBD.
- **ADR-SEC-008:** sandbox technology and strength require platform prototype and verification.

These records express architectural direction. They do not select specific libraries or authorize implementation.

## 4. Open decisions

1. Which Windows isolation primitives meet the required threat model?
2. Which actions require re-authentication versus approval confirmation?
3. What audit retention periods are appropriate?
4. Which encryption-at-rest mechanism and recovery model will be used?
5. What is the acceptable emergency-stop latency per operation class?
6. How will signing keys be protected and rotated?
7. What independent integrity anchor is practical for the local-first deployment?
8. What third-party security review is required before external release?
9. Which privacy and legal obligations apply to target distribution regions?
10. What is the policy for local administrators and other OS users?

## 5. Approval boundary

Design direction is approved for documentation. Implementation, installation, repository modification, credential connection, policy changes, provider activation, external transmission and live operations require separate explicit authorization.

## 6. Exit criteria

The security phase is complete for architecture planning when each requirement has a component owner, enforcement point, test, failure behavior and unresolved decision record.
