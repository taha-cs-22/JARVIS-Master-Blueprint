# ADR-0005 — Adaptive Presentation Is Separate from Identity and Authority

**Status:** Accepted user decision. **Decision class:** Product/architecture invariant. **Implementation authorization:** Not granted.

## Context
The user approved a visual presence that can adapt to conversational context while retaining a single coherent JARVIS identity and governance model.

## Decision
Presentation forms:
1. Energy Core Mode.
2. Holographic Avatar Mode inspired by the user-provided Lisa reference.
3. Hybrid Mode combining Core and avatar.

JARVIS may select/switch smoothly based on conversation, activity, user attention, operational state, accessibility settings, resources and explicit user override.

## Non-negotiable separation
Presentation cannot alter JARVIS identity, persona authority, voice identity, memory, permissions, autonomy mode, approval policy, trust roots, runtime ownership or audit. Visibility modes remain separately governed by ADR-0003. Hidden mode cannot auto-open.

## Consequences
Implement a presentation selector that consumes read-only context and emits view preferences only. User override takes precedence. Resource-aware rendering and reduced-motion support are required. The selector must not make operational claims or fabricate work state.

## Rejected alternative
Coupling avatar choice to a different persona, memory, agent identity or permission set is rejected.

## Revisit
Changing presentation forms or separation boundaries requires explicit user decision and a new ADR.
