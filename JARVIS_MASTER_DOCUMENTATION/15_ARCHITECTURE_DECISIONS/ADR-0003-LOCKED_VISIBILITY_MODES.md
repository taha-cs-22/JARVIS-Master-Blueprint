# ADR-0003 — Locked Visibility Modes

**Status:** Accepted user decision — LOCKED. **Decision class:** Product invariant. **Implementation authorization:** Not granted.

## Context
The user selected three predictable visibility modes. They are foundational interaction choices and must not be replaced by an implementation agent's preferred dashboard or window model.

## Decision
- **Immersive Mode:** large central purple holographic Energy Core during active conversation.
- **Compact Mode:** small floating circular Energy Core in a screen corner for lightweight voice interaction.
- **Hidden Mode:** no visible UI while the authorized background runtime and local wake-word continue.

## Explicit constraints
Hidden mode does not mean runtime shutdown, loss of policy, or permission bypass. It must not auto-open a window. Notifications and audio follow privacy preferences. Immersive mode must not become a dense text dashboard. Compact mode must preserve a clear route back to the main workspace.

## Alternatives
A conventional always-open dashboard, replacing the Energy Core with a chat transcript, or changing the three modes into unrelated layouts were not selected.

## Consequences
Visibility is a distinct state dimension. Presentation form and workspace are separate dimensions. State cues must be accessible, and runtime behavior must be consistent across all modes.

## Revisit
Only the user may unlock or change these modes through an explicit decision. No visual redesign or performance optimization may silently redefine them.
