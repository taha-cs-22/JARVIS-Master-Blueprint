# Security Testing and Release Gates

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

Test identity spoofing, unauthorized local IPC, replay, stale/widened approvals, prompt injection, path traversal, command injection, tool scope bypass, cross-project memory leakage, secret exposure, provider fallback egress, dependency tampering, update rollback, audit corruption, backup restore, and cancellation races.

Release gate requires threat-model review, dependency/license audit, secret scan, authorization tests, privacy review, audit integrity, recovery drill, accessibility/performance acceptance, and known-risk sign-off.

Report test selection, environment, tool versions, findings, false positives, skips, limitations, and residual risk. Passing tests do not establish that a host is clean.
