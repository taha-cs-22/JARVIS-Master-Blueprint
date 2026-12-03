# ADR-0001 — Voice-First Conversation and Suggest Autonomy

**Status:** Accepted user decision. **Decision class:** Product invariant. **Implementation authorization:** Not granted.  
**Source:** Explicit user-approved product direction and subsequent clarifications.

## Context
JARVIS is intended as a persistent personal intelligent operations platform. A typed-prompt-first chatbot or an assistant that autonomously executes inferred intentions conflicts with the desired human-led relationship, privacy posture and safety model.

## Decision
1. Natural voice conversation is the primary interaction path; typing remains a fallback/accessibility channel.
2. Local wake-word is approved.
3. Egyptian Arabic is first-class, with natural adaptive Arabic/English technical terminology and cinematic-but-clear delivery.
4. Autonomy mode is Suggest: research, analyze, discover, challenge, simulate and propose within permitted scope.
5. Execution, delegation, external writes, deployment, purchases, permission changes and consequential actions require explicit, scoped user approval.

## Alternatives considered
- Typed command/chat as the primary interaction: rejected as contrary to the voice-first product vision.
- Full autonomous execution by default: rejected because inferred intent and agent confidence are not user authorization.
- Voice-only with no alternative: rejected as an accessibility and resilience failure.

## Consequences
Conversation, planning and execution are separate states. The system needs a local wake pipeline, robust dialogue state, explicit approval contracts, action-gate enforcement, audit and accessible alternatives. UI animation or verbal phrasing cannot imply work has started. Tests must cover ambiguous intent, false approval, scope widening, prompt injection, interruption and cancellation.

## Revisit conditions
Only an explicit user decision can change the primary interaction or autonomy model. A product/technology recommendation cannot silently revise this ADR.
