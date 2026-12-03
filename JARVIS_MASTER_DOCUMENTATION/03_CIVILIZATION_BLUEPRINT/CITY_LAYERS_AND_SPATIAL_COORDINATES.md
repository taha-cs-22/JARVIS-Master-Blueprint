# City Layers and Spatial Coordinates

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

## 1. Spatial model
JARVIS City is an infinite conceptual world with hybrid urban planning and hybrid personality. “Infinite” means the registry and map can expand without a fixed district count; it does not mean infinite compute, memory, rendering or workforce. The current approved base contains 12 numbered districts plus JVC-∞ Expansion Frontier.

## 2. Three spatial layers
- **Surface City:** districts, neighborhoods, buildings, plazas, transit hubs, visible missions and accessible operational projections.
- **Subterranean Network:** runtime services, data/storage, event routing, trust boundaries, backup/recovery, infrastructure dependencies and service relationships.
- **Sky and Orbital Layer:** high-level knowledge networks, long-range scenarios, connected specialist worlds, external provider relations and future expansion concepts.

A capability may have a surface building and subterranean service dependencies; a spatial link does not mean the service is hosted in that physical-looking building.

## 3. Spatial identity and coordinates
Each place has a stable registry ID independent of its coordinates. Spatial metadata includes parent ID, layer, district, neighborhood, local coordinate, orientation, scale/LOD, visibility policy, semantic tags and renderer asset reference. Coordinates are presentation metadata only; they do not define ownership, authority, security scope or resource allocation.

## 4. Hierarchical address
City → layer → district → neighborhood → complex → building → facility → capability view → mission/artifact view. Each step resolves to stable entity IDs. A breadcrumb and conversational anchor allow return to the prior scale without losing session context.

## 5. Scale and infinite expansion
Use hierarchical tiling/streaming and level-of-detail rather than loading the whole world. New districts/worlds are registered through capability lifecycle and expansion governance. Unknown territory remains visibly unclassified until reviewed. The registry—not the renderer—defines what exists.

## 6. Navigation and accessibility
Support spatial navigation, search, natural-language/voice destination resolution, breadcrumbs, minimap, district index, mission route, and non-spatial list/tree navigation. Restricted details are filtered before rendering. Users can navigate without motion, 3D camera control or color discrimination.

## 7. Visibility and presentation
Immersive mode retains the large central purple Energy Core and minimal text. Compact mode retains the small floating core. Hidden mode renders no visible UI while background runtime and local wake-word continue. “Show work” opens City projection, not a command center or alternate execution authority.

## 8. Integrity rules
No decorative building, vehicle, agent, weather effect or resource indicator may imply a capability or metric that does not exist. Simulated/illustrative content is labeled. Stale source feeds remain stale; unknown values remain unknown.

## 9. Acceptance
Stable IDs through zoom levels; no duplicate runtime; accessible non-spatial navigation; truthful live/simulated distinction; bounded streaming/render cost; Hidden mode never opens a window; district and building links resolve to registry records.
