# Security Decisions and Traceability

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

| Control ID | Requirement | Design authority | Verification |
|---|---|---|---|
| SEC-01 | Default-deny on ambiguity | Policy model | Missing-scope tests |
| SEC-02 | Explicit human approval | Governance | Approval boundary tests |
| SEC-03 | Least privilege for agents/tools | Capability model | Escalation tests |
| SEC-04 | Secrets never in logs/prompts | Secrets policy | Secret canary tests |
| SEC-05 | External egress classified/redacted | Privacy policy | Provider egress tests |
| SEC-06 | Audit integrity required | Audit ledger | Tamper/gap tests |
| SEC-07 | Safe recovery and no replay | Recovery | Interrupted action tests |
| SEC-08 | Device trust/revocation | Identity model | Revoked device tests |
| SEC-09 | Incident response preserves evidence | Incident process | Tabletop exercises |
| SEC-10 | Supply chain review | Dependency policy | Lock/hash/license review |

All controls require implementation mapping before release; this document does not assert that controls already exist.
