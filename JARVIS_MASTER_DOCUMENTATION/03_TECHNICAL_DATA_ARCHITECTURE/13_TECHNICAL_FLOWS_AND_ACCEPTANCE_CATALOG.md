# Technical Flows and Acceptance Catalog

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

| Flow | Critical checks | Acceptance evidence |
|---|---|---|
| Voice request | Wake, capture, consent, transcript, interrupt | Arabic task success and latency |
| Planning | Clarification, assumptions, provenance | User can inspect/edit proposal |
| Approval | Exact scope, expiry, revocation | Deny stale/widened approval |
| Agent dispatch | Budget, least privilege, schema | No scope escalation |
| Tool invocation | Action gate, idempotency, audit | No direct model-to-tool execution |
| Memory recall | Isolation, sensitivity, freshness | No cross-project leakage |
| External inference | Classification, redaction, provider | No forbidden data egress |
| City projection | Source-linked runtime state | No fabricated activity |
| Recovery | Checkpoint, reconcile, resume | No duplicate side effects |
| Deletion/export | Dependency lineage, backup policy | Verifiable user data control |

Every test run records exact environment, version, test selection, results, skips, artifacts, and limitations. These catalog entries define future tests; they do not claim tests have run.
