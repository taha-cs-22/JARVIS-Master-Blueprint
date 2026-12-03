# Civilization OS, Economy, Transit and History

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

## 1. Civilization OS responsibility
Civilization OS owns the virtual world's registry and lifecycle metadata: districts, neighborhoods, buildings, facilities, capability relationships, city events, construction proposals, missions as projections, history, archive references and city read models. It consumes authoritative runtime state; it is not a second orchestrator, policy engine, agent runtime or data authority.

## 2. Registry and lifecycle
Every district, neighborhood, building, facility and world has a stable ID, parent, owner, purpose, capability links, version, lifecycle, trust zone, data classes, resource budget, interfaces, health source and provenance. Proposed entities remain non-operational. Activation requires review, real service binding, tests and explicit approval.

## 3. Digital population
Agents are workforce entities with identity, role, skill, task, model profile, health, resource budget, permissions, memory scope and audit trail. Population visualization derives from Agent Registry and scheduler events. Decorative characters cannot be counted as actual workers. Retired agents remain in history but are not shown as active.

## 4. Economy and resource ledger
Resource dimensions:
- CPU time and worker slots
- RAM and optional GPU/VRAM
- Storage and I/O
- Network and bandwidth
- API requests and provider quota
- Input/output tokens and model cost
- Agent execution time
- Energy where measurable
- External monetary cost
- Human attention and interruption budget

For each resource track budget, reserved, consumed, forecast, remaining and measurement confidence separately. Measured, estimated, reserved and forecast are different semantic types. A forecast is not an actual balance. Currency and billing period must be explicit.

## 5. Resource events
ReservationCreated, ReservationReleased, UsageMeasured, UsageEstimated, BudgetThresholdReached, BudgetExceeded, ProviderChargeReported and ResourceReconciled. Events link to mission/work package, provider/device, timestamp, unit, source and correlation. The authoritative Resource Manager enforces limits; the city renders read-only projections.

## 6. Transit model
Physical routes navigate spatial map. Neural routes represent conversation/context transitions. Knowledge routes connect entities and evidence. Trust routes represent authorization boundaries. Mission routes represent task dependencies and progress. Transit does not confer access, approval or capability.

## 7. History and events
Record construction proposals, capability activation/deprecation, mission milestones, policy decisions, resource events, incidents, backup/recovery, user-approved decisions and world expansion. Each record has event ID, actor, event/record time, provenance, version, sensitivity and authoritative source pointer. Audit ledger remains authoritative.

## 8. Archive and time
City history supports timeline, as-of views and version comparisons. Historical projections preserve the schema/version and source hash. Retention and deletion follow data sovereignty policy. A historical city view cannot be mistaken for current runtime state.

## 9. Acceptance
Registry consistency; no ghost agents; resource values reconcile with source manager; estimated/forecast labels; event provenance; time-aware history; access filtering; lifecycle transitions and archive retention.
