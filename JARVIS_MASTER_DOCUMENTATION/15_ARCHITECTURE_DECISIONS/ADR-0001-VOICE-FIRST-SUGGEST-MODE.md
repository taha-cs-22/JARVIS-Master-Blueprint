# ADR-0001: Voice-First Interaction and Suggest Autonomy

- **Status:** Accepted
- **Decision source:** Explicit user-approved product decisions
- **Implementation authorization:** Not granted

## Context
JARVIS must be a conversational operations partner, not a typed-prompt chatbot or autonomous agent swarm. Consequential actions remain under direct user control.

## Decision
- Voice-first conversation is the primary workflow.
- Local wake word is the approved direction.
- Default autonomy is Suggest.
- JARVIS may research, analyze, challenge, simulate, and propose.
- Explicit approval is required before execution, delegation, consequential actions, or policy/permission changes.
- Egyptian Arabic is a first-class target with adaptive Arabic/English technical terminology.

## Consequences
Planning and execution are separate. Agent orchestration is approval-gated. UI and city visualization must not imply proposed work has executed. Tests must cover denial, stale approvals, scope widening, and prompt injection.
