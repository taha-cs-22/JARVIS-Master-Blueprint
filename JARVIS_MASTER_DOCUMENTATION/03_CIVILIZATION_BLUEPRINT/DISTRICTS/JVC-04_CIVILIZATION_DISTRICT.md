# JVC-04 — Civilization District

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

## Purpose
Operate the city's registry, lifecycle, relationships, population projections, resource economy, events, and history.

## Neighborhoods
Registry Hall; Lifecycle Quarter; Agent Society Commons; Economy Exchange; City History Museum; Population Services.

## Facilities
Entity registry; capability registry; lifecycle coordinator; relationship index; event archive; agent directory; resource ledger; city-state projection; construction/deprecation records.

## Responsibilities
Maintain canonical IDs and relationships; reconcile runtime events into city read models; track capability states; show real agent assignments and resource budgets; preserve versioned history.

## Boundaries
Civilization OS is not the mission orchestrator, policy engine, or source of truth for service internals. It cannot create agents with permissions or mark unverified capabilities Active.

## Economy
Separate budgets, reservations, consumption, estimates, and remaining capacity. Human attention is a resource signal, not a metric to exploit.

## Acceptance
Registry consistency, event replay, lifecycle audit, resource reconciliation, and correct distinction between simulated and live population.
