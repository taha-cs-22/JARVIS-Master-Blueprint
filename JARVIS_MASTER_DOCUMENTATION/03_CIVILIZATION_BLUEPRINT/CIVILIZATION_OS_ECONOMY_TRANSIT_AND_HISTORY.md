# Civilization OS, Economy, Transit and History

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

## Civilization OS
Owns registry, capability lifecycle, relationships, city events, missions, persistence, versioning, health projections, construction records, and archive transitions. It consumes authoritative runtime state; it does not become a second orchestrator or policy engine.

## Digital population
Agents are represented as workforce entities with identity, role, skill, task, health, resource budget, permissions, and audit trail. Population visualization is derived from registry and scheduler state; no decorative agent count may be reported as actual workforce.

## Economy
Resource units: CPU time, RAM, storage, network, API requests, tokens, agent time, energy, external monetary cost, and human attention. Record budget, reserved, consumed, forecast, and remaining separately. Forecast is not actual balance.

## Transit
Physical routes navigate the spatial map. Neural routes represent conversational/context transitions. Knowledge routes connect entities and evidence. Trust routes represent authorization boundaries. Mission routes represent task dependencies and progress. Transit does not confer access.

## History and events
Record construction, capability activation/deprecation, mission milestones, policy changes, resource events, incidents, recovery, and user-approved decisions. Every event has timestamp, actor, provenance, version, and sensitivity. The city day/night/weather cycle is ambient presentation and must not alter runtime scheduling or imply real-world conditions.
