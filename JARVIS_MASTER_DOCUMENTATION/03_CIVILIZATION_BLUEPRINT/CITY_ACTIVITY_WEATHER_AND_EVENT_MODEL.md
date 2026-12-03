# City Activity, Ambient World and Event Model

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

## Purpose
Make the city feel alive through day/night, weather-like ambience, infrastructure activity, transit, construction, and events without confusing atmosphere with operational truth.

## Ambient dimensions
Time-of-day lighting; abstract weather and environmental mood; district activity; transit animation; construction stages; event markers; seasonal or milestone themes. Ambient cycles are decorative simulation parameters unless explicitly linked to a real calendar event.

## Operational events
Mission started/blocked/completed; agent assigned/idle; capability activated/degraded; approval pending/expired; resource pressure; incident; backup/recovery; city expansion proposal. Each event references an authoritative event ID and timestamp.

## Activity projection
Render activity from runtime read models and event streams. If the event feed is delayed or unavailable, show stale/degraded status rather than inventing movement. Agent avatars are representations of registered workforce entities only.

## User control
Allow reduced motion, quiet ambience, visual density, event filtering, and pause of decorative cycles. Ambient effects never change task priority, scheduling, permissions, or real-world conditions.

## Acceptance
Replayable event projections; no fabricated activity; clear stale state; reduced-motion support; deterministic ambient behavior in tests.
