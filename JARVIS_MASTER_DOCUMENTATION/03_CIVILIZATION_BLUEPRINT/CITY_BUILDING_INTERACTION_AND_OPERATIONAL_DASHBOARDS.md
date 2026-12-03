# City Building Interaction and Operational Dashboards — Detailed Contract

**Status:** Approved design. **Implementation authorization:** None.  
**Purpose:** Define how users inspect buildings and request contextual views without turning City navigation into an authority bypass.

## 1. Building interaction
Selecting a building opens its contextual view using the canonical building ID. The view includes purpose, director/owner, lifecycle, registered capabilities, workforce, facilities, active approved missions, dependencies, inputs/outputs, data classes, permission summary, resource use, health, recent events, history, version and related documentation. Restricted fields are omitted or abstracted before rendering.

## 2. Dashboard composition
A dashboard is a read model assembled from authoritative services. It must declare source services, entity IDs, last-updated timestamps, freshness, confidence/verification status, access filtering and unavailable data. It must not invent metrics, live agents, task progress, resource consumption or service health.

## 3. Natural-language navigation
The user may say “show work”, “open the Product Factory”, “show this mission”, “what is happening in this building?” or “compare these two projects”. Resolve canonical IDs from current context and registry. If multiple matches remain, ask one clarification. Preserve conversation and navigation history.

## 4. Contextual dashboards
Support views for a specific task, building, factory, idea, project, agent, mission, workflow, data flow, system or district. Layout is chosen by intent and accessibility; it is not a fixed global dashboard. The user may pin, compare or return to the prior workspace.

## 5. Actions and controls
Dashboard controls submit typed intents to owning services. Read-only actions (inspect, filter, navigate, compare) may be available under view permission. Consequential actions (start, stop, assign, approve, deploy, delete, publish, change policy) must pass identity, policy, approval, budget and audit checks. A button or visual control never grants permission.

## 6. Workforce visualization
Agent cards show registered identity, role, current approved assignment, state, budget and last update. A decorative agent/avatar must be clearly marked as ambient, not a real worker. Stale scheduler data must be labeled stale.

## 7. Resource and economy visualization
Distinguish budgeted, reserved, measured, estimated, consumed and forecast values. Show units, time window, source and confidence. Human attention is a planning signal, not an optimization target to exploit.

## 8. Accessibility and privacy
Every spatial dashboard has a structured list/table alternative. Keyboard and screen-reader navigation, focus management, high contrast, reduced motion and non-color state cues are required. Sensitive information must not leak through labels, counts, thumbnails, spatial position or notification previews.

## 9. Failure behavior
Missing service → partial dashboard with unavailable marker. Stale projection → timestamp and refresh affordance. Access denied → no sensitive metadata leakage. Entity ID mismatch → stop and resolve identity. Runtime disconnected → read-only cached view only when safe and labeled.

## 10. Acceptance
Canonical ID resolution, source/freshness disclosure, permission-filtered projections, no invented status, accessible non-spatial alternative, read/action separation, and proof that consequential actions still pass the central action gate.
