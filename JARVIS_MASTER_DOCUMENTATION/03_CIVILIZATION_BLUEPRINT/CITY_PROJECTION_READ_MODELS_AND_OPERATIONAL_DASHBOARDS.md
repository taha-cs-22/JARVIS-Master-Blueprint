# City Projection Read Models and Operational Dashboards

**Status:** APPROVED DESIGN baseline. **Implementation authorization:** None.

## 1. Projection boundary
JARVIS City renders read models derived from authoritative runtime, registry, scheduler, audit, and resource data. It is not a second source of truth and cannot dispatch work directly. Any interactive city action creates a typed intent routed through the same policy/approval/action gate as voice and desktop.

## 2. Projection types
City overview; district view; neighborhood view; building view; mission route; agent/workforce view; resource/economy view; history/archive; simulation world; frontier exploration. Each projection identifies its source timestamp and freshness.

## 3. Operational dashboards
A building dashboard may expose purpose, owner/director, actual capabilities, current status, mission links, workforce assignments, resource budget versus measured consumption, recent events, evidence, risks, and permitted controls. Unavailable telemetry is displayed as unavailable, never fabricated or interpolated as fact.

## 4. City state cues
Distinguish actual, estimated, simulated, stale, degraded, and unknown states using labels and accessible cues—not color alone. Ambient weather/day-night/activity are decorative simulation and never represent real system health unless explicitly linked to measured data.

## 5. Navigation
Spatial navigation, search, breadcrumbs, minimap, district index, mission route, and accessible non-spatial list/tree view. User can request “show work” to open City. Hidden mode remains hidden; no navigation request should unexpectedly break the locked visibility behavior.

## 6. Acceptance
Compare projection against source records; inject stale telemetry; test missing source, permission denial, reconnect, reduced motion, low-resource mode, and a city action with expired approval. The renderer must not mutate authoritative state.
