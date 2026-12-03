# Audit Ledger Integrity and Review

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

Audit records who/what/when/where/why: principal, action, target, scope, policy snapshot, approval, tool/agent, start/end, outcome, resource use, evidence, correlation/causation, integrity metadata. Record denied attempts and policy decisions without leaking sensitive payloads.

Audit is separate from debug logs. Restrict write/delete access; use append-only or tamper-evident chaining where feasible; anchor hashes/checkpoints; detect gaps and rollback. Audit failure blocks consequential execution.

Review supports filtering, export, redaction, integrity verification, and human-readable explanations. Memory and agent summaries never replace the authoritative audit ledger.
