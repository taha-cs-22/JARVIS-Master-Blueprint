# ADR-0005 — Adaptive Presentation Is Separate from Identity and Authority

**Status:** ACCEPTED USER DECISION. **Implementation authorization:** None.

## Decision
JARVIS supports Energy Core Mode, Holographic Avatar Mode, and Hybrid Mode. It may adaptively switch presentation based on context, activity, attention, operational state, user override, accessibility, and resources.

## Hard boundaries
Presentation changes cannot alter JARVIS identity/persona, voice, memory, permissions, autonomy, approval policy, or runtime authority. Visibility modes remain separately locked. Hidden cannot auto-open a window.
