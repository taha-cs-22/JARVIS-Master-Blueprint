# CAP-001 — Conversational Intelligence

**Status:** APPROVED DESIGN. **Implementation authorization:** None. **Primary owner:** Intelligence Runtime.

## Purpose
Understand natural spoken requests, maintain conversational continuity, clarify ambiguity, co-plan ideas, and explain outcomes in natural Egyptian Arabic/English mix.

## Scope
Intent and entity extraction; dialogue state; clarification; context selection; proposal generation; mission decomposition after approval; response generation; interruption and turn management. It is not the policy engine or action executor.

## Interfaces
Consumes audio/transcript events, session context, user preferences, authorized memories, task state and tool-result summaries. Produces structured intent, clarification questions, proposal objects, and user-facing responses.

## Dependencies and data
Voice runtime, model gateway, context service, memory adapter, knowledge verification, notification/attention policy. Conversation data is personal/project data and follows scope, sensitivity, retention and provider-egress policy.

## Security and authority
Model output is untrusted. It cannot grant permissions, approve a work package, or invoke privileged tools directly. Consequential ambiguity must be clarified. Silence is not approval.

## Resource model
Bounded context, token/API budget, latency ceiling, speech-turn interruption and queue limits. Preserve responsiveness for voice and desktop.

## Lifecycle and failures
Unavailable provider → ask/queue or use approved fallback without wider data egress. Low confidence → clarify. Lost context → disclose and recover from authoritative state. Cancellation → stop generation and reconcile any in-flight request.

## Acceptance
Egyptian Arabic/English code-switch tests; ambiguity and correction tests; context isolation; prompt-injection resistance; interruption; provider outage; no-action-without-approval; evidence-backed summaries.
