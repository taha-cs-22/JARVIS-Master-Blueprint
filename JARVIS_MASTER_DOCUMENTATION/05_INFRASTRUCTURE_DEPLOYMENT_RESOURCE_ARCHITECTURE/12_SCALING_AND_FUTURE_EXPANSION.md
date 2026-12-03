# Scaling and Future Expansion — Governed Growth Architecture

**Status:** Approved design direction. **Implementation authorization:** None.

## 1. Growth model
JARVIS begins as a personal local-first desktop platform. Future growth may include trusted companion devices, additional specialist worlds, optional external services, richer agent workforce, larger knowledge collections and more capable simulation. Logical extensibility does not imply that distributed infrastructure is required now.

## 2. Stable boundaries
Identity, policy, approval, audit, data ownership, provenance and capability contracts remain stable as topology evolves. New nodes/services must use the same action gate and least-privilege model. A remote component is a separate trust boundary, not an extension of local trust.

## 3. Expansion triggers
Expansion requires a measured bottleneck or explicit user goal, clear value, current-state baseline, alternatives, threat/privacy review, data residency/egress, compatibility, resource/cost forecast, maintenance ownership, migration, rollback and acceptance evidence.

## 4. Avoid premature scale
Do not introduce clusters, microservices, multi-user tenancy, always-on cloud, distributed databases or complex orchestration solely for hypothetical future scale. Prefer modular monolith/adapters and bounded local workers until measured requirements justify another topology.

## 5. City scale versus runtime scale
The City is infinite as a logical world and registry namespace. Active runtime population, loaded assets, simulation, workers, storage, network and provider use remain bounded by explicit budgets and approvals. Infinite City expansion must not imply infinite compute.

## 6. Migration and compatibility
Use versioned contracts, capability lifecycle, data migration plans, dual-read/rollback only where safe, compatibility testing and deprecation windows. Preserve historical identity and provenance.

## 7. Acceptance
Every expansion proposal includes measured need, cost, security/privacy, ownership, compatibility, rollback, resource limits and a no-expansion alternative. No topology change or external service is activated without explicit approval.
