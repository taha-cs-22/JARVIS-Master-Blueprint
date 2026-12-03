# Infrastructure Decisions and Traceability

**Status:** APPROVED DESIGN; open technology decisions retained. **Implementation authorization:** None.

| ID | Decision/requirement | Current state | Evidence required |
|---|---|---|---|
| INF-01 | Post-logon background runtime | Approved design | Startup/reconnect test |
| INF-02 | No auto-open UI | Locked | Logon acceptance |
| INF-03 | Local IPC only by default | Approved design | Port/interface scan |
| INF-04 | Hosted API first, local models deferred | Approved strategy | Provider/privacy benchmark |
| INF-05 | Resource-aware scheduling | Approved design | Target hardware profiling |
| INF-06 | Database technology | Open | Concurrency/storage benchmark |
| INF-07 | 3D renderer | Open | Integrated GPU performance |
| INF-08 | External service egress | Approval-gated | Data-flow/security review |
| INF-09 | Update/rollback design | Required | Restore and rollback drill |
| INF-10 | Device trust | Required | Enrollment/revocation tests |
