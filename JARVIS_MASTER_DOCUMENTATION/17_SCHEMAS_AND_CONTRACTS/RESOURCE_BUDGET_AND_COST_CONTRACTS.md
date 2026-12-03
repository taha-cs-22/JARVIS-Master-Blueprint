# Resource Budget and Cost Contracts

**Status:** Approved logical contract. **Implementation authorization:** None.

## Budget object
Fields: budget_id, owner_id, scope_type, scope_id, parent_budget_id, currency, period, cpu_limit, memory_limit_bytes, gpu_limit, storage_limit_bytes, network_limit_bytes, token_limit, api_request_limit, worker_time_limit, monetary_limit, concurrency_limit, duration_limit, retry_limit, warning_thresholds, hard_stop_policy, approval_reference, created_at, expires_at, version and audit_reference.

## Reservation and consumption
Reservation is an atomic claim against the parent budget. Consumption records actual measured values and source. Estimates are separate and include method/confidence. Reconciliation must prevent double counting shared resources. A reservation cannot silently exceed remaining capacity.

## Enforcement
Scheduler checks budget before dispatch and during execution. Hard limits trigger checkpoint/cancel/pause according to the work-package contract. Safety and audit processes retain protected headroom. A budget change is a consequential setting and requires explicit authorization when it increases cost, exposure or resource contention.

## Cost model
Record provider, service, unit, quantity, currency, pricing source/date, free-tier allowance, estimate/actual status and invoice/usage reference where available. Unknown price is not zero cost.

## Acceptance
Parent-child invariants, concurrent reservation tests, actual/estimated distinction, hard-stop behavior, cancellation, cost conversion provenance and no unapproved paid usage.
