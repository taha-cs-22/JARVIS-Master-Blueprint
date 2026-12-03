# CAP-003 — Civilization OS and JARVIS City

**Status:** APPROVED DESIGN. **Implementation authorization:** None. **Primary owner:** Civilization Runtime.

## Purpose
Manage the virtual city's registry, spatial hierarchy, capability/building lifecycle, events, missions, history, resources and read models.

## Scope
Infinite conceptual scale; hybrid urban planning/personality; 12 districts plus Expansion Frontier; Surface, Subterranean, Sky/Orbital layers; transit classes; buildings and facilities; directors and digital population; economy; events and archives; Nexus, Unknown Vault, Possibility Observatory and Regeneration Complex.

## Interfaces
Consumes authoritative runtime events, capability registry, scheduler, resource and audit read models. Produces city projections, navigation, lifecycle proposals and building dashboards. Every city action becomes a typed intent through the common action gate.

## Data and dependencies
Spatial entities, district/building descriptors, capability IDs, event history, resource observations, agent assignments and artifact links. The city is not a replacement database for source services.

## Security and authority
City is a projection, not an execution authority. Building/director/agent visualization does not create a real capability or permission. Simulated ambience is labeled and cannot impersonate telemetry.

## Resource model
LOD, scene complexity, asset cache, frame rate, CPU/GPU/RAM and streaming budgets. Infinite scale is virtual navigation, not infinite resources.

## Failures
Stale feed → show stale; missing capability → mark unknown; renderer failure → accessible list/tree fallback; policy denial → explain denial and do not mutate.

## Acceptance
Registry-to-city parity, no fabricated workers/resources, projection freshness, permission denial, accessibility alternative, Hidden-mode compliance and performance on target hardware.
