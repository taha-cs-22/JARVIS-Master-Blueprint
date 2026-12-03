# Verification and Acceptance Matrix

**Status:** Test design only; no results claimed.

| Area | Verification | Pass condition |
|---|---|---|
| License | Inspect repository and transitive notices | Compatible and attributable |
| Security | Threat model and static review | No unbounded privilege/data egress |
| Privacy | Data-flow and retention review | Allowed data classes only |
| Architecture | Adapter conformance | Core contracts unchanged |
| Reliability | Timeout/cancel/retry/failure injection | Bounded and recoverable |
| Performance | Target hardware benchmark | Within measured budgets |
| Quality | Task benchmark and human review | Meets task-specific threshold |
| Compatibility | Windows/runtime integration | No lifecycle conflict |
| Rollback | Disable/revert exercise | No irreversible coupling |

Record exact commit, versions, environment, commands, data fixtures, results, skips, and limitations.
