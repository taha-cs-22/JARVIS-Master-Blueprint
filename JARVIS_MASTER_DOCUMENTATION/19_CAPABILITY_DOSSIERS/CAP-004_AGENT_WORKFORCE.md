# CAP-004 — Agent Workforce and Organization

**Status:** APPROVED DESIGN. **Implementation authorization:** None. **Primary owner:** Operations Orchestrator.

## Purpose
Coordinate specialist agents as a bounded workforce that executes only user-approved work packages.

## Agent descriptor
Stable identity/version; role; skills; model profile; tool allowlist; memory scope; permission ceiling; data classes; resource budget; timeout; output schema; supervisor; audit principal; performance history.

## Interfaces
Consumes approved missions/work packages, dependency graph, resource reservations, policy decision and context package. Produces structured work results, artifacts, evidence, logs, usage and unresolved issues.

## Lifecycle
Registered → eligible → assigned → running → blocked/awaiting approval → verifying → completed/partial/failed/cancelled → archived. Assignment is not permission escalation.

## Security and governance
Least privilege, task-scoped credentials, isolation, prompt-injection defense, output validation, no self-approval, no hidden delegation, no unrestricted agent spawning. Consensus is advisory only.

## Resource model
Per-agent concurrency, CPU/RAM, token/API/cost, wall-clock and tool-call budgets. Scheduler protects system headroom and supports cancellation.

## Failure behavior
Worker crash → checkpoint/reconcile; tool timeout → bounded retry only if idempotent; budget exhausted → stop; policy unavailable → deny; conflicting results → independent review.

## Acceptance
Zero scope bypasses; every invocation audited; cancellation/recovery; budget enforcement; output schema; reproducible golden tasks; independent quality gate.
