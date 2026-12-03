# Energy Core and Visual Interaction — Detailed Specification

**Status:** Approved visual baseline. **Implementation authorization:** None.

## 1. Visual identity
The Energy Core is a premium purple/violet/magenta holographic presence, not a generic cyan atom, flat dashboard or text-heavy chat window. Its form is responsive and expressive while remaining legible and resource-aware.

## 2. Locked visibility modes
- **Immersive:** large central purple holographic Energy Core during active conversation.
- **Compact:** small floating circular Energy Core in a screen corner for lightweight voice interaction.
- **Hidden:** no visible UI while the authorized background runtime and local wake-word continue; never auto-open the window.

These modes are locked. A redesign requires explicit user decision and ADR update.

## 3. Separate adaptive presentation forms
Energy Core, Holographic Avatar and Hybrid are separate from visibility modes. Automatic switching may respond to context/activity/attention/operational state/accessibility/resource limits, respecting user override. It cannot change identity, persona, voice, memory, permissions, autonomy or approval.

## 4. Runtime state mapping
Represent Idle/Ambient, Wake Detected, Listening, Processing, Speaking, Clarifying, Planning, Proposal Ready, Approval Required, Approved Work, Paused, Waiting Dependency, Verifying, Completed, Degraded and Fault. The visualizer consumes read-only authoritative runtime events. It must not invent operational status or show success merely because a model said so.

## 5. Visual behavior
Use smooth transitions and consistent state semantics. Critical states require accessible labels and non-color cues. Avoid excessive particles, flashing or constant motion. Reduced-motion mode must preserve meaning. User can override presentation and visibility.

## 6. Interaction
The Core supports listening/mute affordances, interruption indication, return-to-conversation, opening Idea Workspace or City when requested, and concise approval/status prompts. It does not host dense project-management controls or direct tool execution.

## 7. Performance
Support progressive fidelity and low-resource rendering. Core voice responsiveness, runtime safety and mission cancellation outrank avatar detail and City ambience. Adaptive quality reduces effects, resolution, animation and geometry under pressure.

## 8. Failure behavior
Renderer failure → retain runtime and recover UI. Missing state stream → show unavailable/stale, not invented state. GPU pressure → fallback to efficient composited Core. Hidden mode → no surprise UI reveal. Audio failure → visual state must not imply active capture.

## 9. Acceptance
Verify three locked modes, state-to-visual correctness, adaptive form separation, user override, Hidden no-auto-open, accessibility, low-resource fallback and no visual authority bypass.
