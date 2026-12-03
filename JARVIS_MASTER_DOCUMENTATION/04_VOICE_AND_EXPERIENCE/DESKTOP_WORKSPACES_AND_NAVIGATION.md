# Desktop Workspaces and Navigation — Detailed Architecture

**Status:** Approved design. **Implementation authorization:** None.

## 1. Purpose
The JARVIS Desktop is an integrated operations environment supporting voice-first interaction, City visualization, projects, dashboards and system administration without forcing the user into one fixed screen. The voice Energy Core and Operations Center are distinct surfaces.

## 2. Workspace model
- **Assistant:** voice interaction and conversational presence.
- **Civilization:** navigable virtual city and spatial hierarchy.
- **Projects:** project workspaces, files, plans, missions and deliverables.
- **Dashboards:** operational views, metrics, comparisons, timelines and reports.
- **Operations Center:** system health, providers, resources, audit, activity, approvals and settings.

These are logical workspaces. Navigation arrangement may evolve, but responsibilities remain distinct. Normal conversation is not transcript-first chat or a persistent dashboard wall.

## 3. Runtime separation
UI and runtime are separate processes/lifecycles. Closing a window does not silently terminate authorized background services. UI restart restores safe workspace context. Runtime shutdown is explicit. Hidden mode requires no open window. UI failure must not corrupt mission state; runtime status remains inspectable after reconnect.

## 4. Navigation
Support direct, voice, search/command palette, deep links, recent entities, breadcrumbs, back/forward, context-preserving split views and saved layouts. Example requests: “وريني المدينة”, “افتح مصنع البرمجيات”, “ركزلي على المهام المتأخرة”, “افتح تفاصيل المشكلة دي”, “وريني سجل التسليم”, “خلي التقرير جنب تقدم المشروع”, “ارجع للمدينة”.

## 5. Persistent visual context
Context stack includes current workspace, entity and version, selected mission/project, open panels, view depth, filters, time range, viewport/scroll where useful and conversation/session reference. Navigation preserves prior context unless user replaces it.

## 6. Multi-view composition
Support mission timeline beside task detail, project progress beside delivery report, building view beside service health, research evidence beside conclusion, and resource usage beside mission status. Each panel declares entity scope, data source, freshness and permissions. Split views cannot create conflicting authoritative copies.

## 7. Universal visual presentation
The presentation engine maps intent and authorized entities to 3D City/district/building, building interior, mission timeline, workflow/dependency graph, project workspace, agent profile, report, chart, table, architecture diagram, simulation, research, comparison, evidence explorer, activity feed, resource monitor or audit explorer. It reuses or composes views from authoritative read models.

## 8. View contract
Each view declares ID/version, supported entity types, data sources, query/read model, access requirements, freshness policy, empty/loading/error states, actions/command targets, export behavior and accessibility metadata. Every data-bearing component exposes source, last update, freshness, missing fields, estimate/simulation label, access limitations and version/query context.

## 9. Voice-to-view resolution
Parse navigation/presentation intent → resolve canonical entity → determine depth/view → check access/data → reuse/compose view → preserve navigation history → open and briefly confirm → ask one clarification if ambiguity materially changes target.

## 10. Security and failure
Access is checked before binding data. No hidden data through aggregates. External labels are sanitized. Commands route through owning service and action gate. Stale source is labeled. Access denial reveals no protected metadata. UI crash does not stop runtime. Unsupported composition falls back to closest truthful supported view.

## 11. Acceptance
Distinct workspaces; accurate voice navigation; context preservation; multi-view composition; authoritative data reuse; freshness and missing-data disclosure; accessible layouts; and runtime/UI lifecycle independence.
