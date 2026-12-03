# Visual Presence and Idea Workspace — Detailed Experience Contract

**Document ID:** JARVIS-EXP-VIS-002  
**Status:** Approved design baseline. No implementation authorization is implied.  
**Provenance:** Expanded from locked visual decisions and explicit Idea Workspace approval.

## 1. Separate three independent dimensions

JARVIS experience has three independent controls which must never be conflated:

1. **Visibility mode** — how much UI is visible: Immersive, Compact, Hidden.
2. **Presentation form** — how JARVIS is visually represented: Energy Core, Holographic Avatar, Hybrid.
3. **Workspace/view** — what the user is looking at: conversation, Idea Workspace, City, project, building, mission, dashboard, or governance view.

A change in one dimension must not silently change another. In particular, changing avatar presentation cannot change JARVIS identity, persona, voice, memory, permissions, autonomy, approval policy, or audit authority.

## 2. Locked visibility modes

### Immersive Mode
A large central purple holographic Energy Core is the focal point during active interaction. The Core communicates listening, thinking, speaking, waiting for approval, working under approval, paused, degraded, and error states through accessible motion/light/sound cues. It must not become a dashboard full of text.

### Compact Mode
A small floating circular Energy Core remains in a screen corner for lightweight voice interaction while the user works elsewhere. It must have predictable placement, focus behavior, input affordances, and a clear way to return to the main workspace without losing context.

### Hidden Mode
No visible UI is shown while the authorized background runtime and local wake-word service continue. Hidden means visually absent, not ungoverned or less secure. Notifications and audio behavior remain subject to privacy settings. Hidden mode must not auto-open the window or unexpectedly reveal sensitive content.

These three modes are locked product decisions. A future redesign requires an explicit user decision and an ADR update; an implementation agent must not reinterpret or replace them.

## 3. Adaptive presentation forms

The three approved presentation forms are:
- **Energy Core Mode:** abstract, responsive purple energy form.
- **Holographic Avatar Mode:** expressive holographic character inspired by the user-provided Lisa reference; the reference is a style direction, not permission to identify or reproduce a real person.
- **Hybrid Mode:** Energy Core integrated with an avatar/presence layer.

JARVIS may recommend or automatically select and smoothly transition among these forms based on conversational context, task type, user attention, operational state, accessibility preferences, and available resources. User override takes precedence. The selection engine must explain or expose why a switch occurred when asked and must support reduced motion and low-resource rendering.

The presentation selector is a view policy only. It has no authority to change identity, role, voice, memory, trust, permissions, approval state, or execution state.

## 4. Energy Core state model

The visualizer consumes read-only state events from the runtime. Suggested states include idle/ambient, wake detected, listening, processing, speaking, clarifying, planning, proposal ready, approval required, approved execution, paused, waiting on dependency, verifying, completed, degraded, and fault. A state must map to a clear and consistent visual/audio/accessibility representation.

The Core must never use color or animation alone to communicate a critical status. It must provide accessible labels and non-color cues in visible modes. The visual layer must not invent operational status or display a success animation merely because a model generated a success claim.

## 5. Idea Workspace purpose

Idea Workspace is a collaborative design environment used while the user and JARVIS are still shaping an idea. It is not the execution console and does not turn a rough spoken idea into an automatically authorized task list.

The approved layout is split-screen:
- one side preserves the live JARVIS voice/conversation experience;
- the other side dynamically builds a visual model of the idea or project.

The visual model can contain problem/opportunity, goals, users, constraints, assumptions, features, workflows, components, architecture, data flows, interfaces, risks, dependencies, milestones, alternatives, and unresolved questions.

## 6. Collaborative refinement

The user and JARVIS can add, edit, remove, reorder, compare, annotate, and question elements. Every meaningful edit is versioned with author, timestamp, rationale, and source (spoken statement, user edit, imported reference, or assistant proposal). The user can compare branches and restore a previous version. Conflicts must be surfaced, not silently overwritten.

JARVIS should translate conversation into proposed model changes and explain material changes. It must distinguish user-confirmed facts from assistant suggestions, assumptions, and externally sourced claims. Provenance and confidence remain attached to the relevant elements.

## 7. Approval and handoff

The Idea Workspace lifecycle is:
1. Capture concept.
2. Clarify goal and boundaries.
3. Build a structured concept model.
4. Explore alternatives and trade-offs.
5. Validate assumptions and identify unknowns.
6. Simulate where useful.
7. Refine collaboratively.
8. Produce a proposal snapshot.
9. Present scope, dependencies, risks, resource estimate, and acceptance criteria.
10. Obtain explicit user approval.
11. Only then create implementation-ready missions/work packages.
12. Execution still passes the normal policy, permission, budget, and audit gates.

Approval is attached to the exact snapshot/hash and defined scope. Any material edit after approval creates a new proposal version and requires renewed approval. Approval to create work packages does not itself authorize executing those packages unless the approval explicitly says so and all policy gates permit it.

## 8. City and contextual views

“Show work” opens JARVIS City, not a generic command center. City is a spatial visualization of the runtime's registered entities, relationships, missions, events, and health. It is a projection/read model, not a second source of truth or execution authority. A user may request a contextual dashboard for a specific task, building, factory, agent, project, or idea.

## 9. Performance and accessibility

Rendering quality is adaptive to device capability, thermal/power state, memory pressure, foreground work, and user preference. The experience must support reduced motion, scalable text, keyboard/switch navigation, screen readers, high contrast, non-color status cues, and a non-animated low-resource mode. The user must be able to override automatic presentation selection.

## 10. Acceptance criteria

- Verify all three locked visibility modes and their transitions.
- Verify adaptive presentation can switch among all three forms without changing identity or authority.
- Verify user override persists according to preference rules.
- Verify Hidden mode never opens a visible window unexpectedly.
- Verify Idea Workspace split-screen continuity during speech.
- Verify provenance and version history for user and assistant edits.
- Verify branch comparison, rollback, conflict handling, and proposal snapshot integrity.
- Verify material edits invalidate prior approval.
- Verify mission/work-package creation is impossible before the required explicit approval.
- Verify City is read-only projection with no direct execution capability.
- Verify low-resource and accessibility modes.

## 11. Ownership and dependencies

Experience owns presentation and workspace behavior; the runtime owns operational state; project/knowledge services own persisted concept data; governance owns approvals; City consumes read models. UI actions submit intents to governed services and never directly grant capabilities.
