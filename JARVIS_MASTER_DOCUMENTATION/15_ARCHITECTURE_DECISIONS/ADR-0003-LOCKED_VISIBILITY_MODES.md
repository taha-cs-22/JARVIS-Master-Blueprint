# ADR-0003 — Locked Visibility Modes

**Status:** ACCEPTED USER DECISION — LOCKED. **Implementation authorization:** None.

## Decision
Three visibility modes are fixed:
- Immersive: large central purple holographic Energy Core during active conversation.
- Compact: small floating circular Energy Core in a screen corner.
- Hidden: no visible UI while background runtime and local wake-word continue.

These modes must not be replaced or redefined without explicit user decision.

## Consequences
Hidden mode never auto-opens. Visual presentation identity is a separate state dimension. All modes must preserve voice, runtime, approval, and accessibility behavior.
