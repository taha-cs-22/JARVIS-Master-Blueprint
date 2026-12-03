# Visual Presence and Idea Workspace

**Status:** APPROVED DESIGN; visibility modes locked  
**Provenance:** Newly authored integration.  
**Implementation authorization:** None.

## Locked visibility modes
1. **Immersive Mode:** large central purple holographic Energy Core during active conversations; no dashboard-first text wall.
2. **Compact Mode:** small floating circular Energy Core in a screen corner, usable while voice interaction continues.
3. **Hidden Mode:** no visible UI while background runtime and local wake-word voice remain available. Hidden mode must not auto-open a window.

These modes are locked and must not be redesigned away.

## Adaptive presentation layer
Supported visual identities:
- Energy Core Mode
- Holographic Avatar Mode (inspired by the supplied Lisa reference)
- Hybrid Mode

JARVIS may smoothly choose among them based on conversational context, activity, attention, and operational state, subject to resource constraints and user overrides. This affects presentation only. It must never change core identity, persona, voice, memory, permissions, autonomy, or approval policy. Presentation selection cannot override the three visibility modes.

## Idea Workspace
A split-screen collaboration surface:
- Conversation/voice remains on one side.
- A dynamic visual model of the idea/project appears on the other.
- The model evolves from concept through features, structure, workflows, architecture, design, risks, and acceptance criteria.
- User and JARVIS can add, edit, compare, branch, and refine elements.
- Changes retain version history and provenance.
- The workspace can show uncertainty, alternatives, unresolved questions, and dependencies.

Only an explicit user approval converts the selected design into work packages or agent assignments. Workspace edits alone are not execution authorization.

## JARVIS City entry
“Show work” opens JARVIS City rather than a conventional command center. City is a spatial projection of runtime and mission data. Any visualized progress must be evidence-backed; hypothetical or simulated work is visibly labelled.
