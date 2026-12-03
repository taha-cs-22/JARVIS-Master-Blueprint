# CAP-001 — Conversational Intelligence

**Status:** Approved design. **Implementation authorization:** None.  
**Owner:** Conversational Intelligence service. **Critical dependencies:** Voice runtime, identity/persona, context continuity, knowledge, policy and model gateway.

## Mission
Provide one coherent JARVIS conversational mind that understands natural speech, maintains relevant context, reasons with evidence, collaborates on ideas and distinguishes discussion from action. It must feel like a persistent intelligent partner rather than a command parser or generic chat interface.

## Scope
Intent and dialogue-state management; natural-language understanding; Egyptian Arabic and English code-switching; entity/reference resolution; clarification; reasoning and response planning; conversation summaries; user correction; multi-turn continuity; uncertainty communication; proposal generation; conversational evaluation. Speech recognition and synthesis are separate adapters; policy enforcement is separate authority.

## Core dialogue states
Idle → Listening → Understanding → Clarifying/Discussing → Planning → Proposal Draft → Approval Required → Authorized Execution Handoff → Verification → Completed/Failed/Cancelled. The system may move back to discussion at any stage. A state transition must be explicit and observable. “Completed” requires evidence from the responsible service.

## Intent classes
Distinguish conversational exploration, question, research, analysis, recommendation, draft creation, plan creation, approval request, execution request, cancellation, inspection and status inquiry. Ambiguous or consequential intent requires clarification. Do not infer approval from enthusiasm, silence, or conversational acknowledgment outside the proposal context.

## Context and memory
Resolve references using current conversation, active workspace and permitted memory with source and freshness metadata. Keep working context distinct from durable memory. User corrections update the relevant representation with provenance. Hindsight or retrieved memory is advisory and cannot grant permissions or override current explicit instructions.

## Reasoning and response contract
Material recommendations state assumptions, evidence, uncertainty, alternatives and next consequence. The assistant must challenge unsupported premises respectfully. It should ask one high-value clarification at a time, avoid unnecessary recaps, and preserve the user's chosen direction. Technical language may code-switch naturally while preserving precision.

## Authority boundary
Conversational Intelligence may formulate proposals and request approvals. It cannot create grants, bypass policy, execute tools, delegate work or mark actions complete. Model output is untrusted input to the action gate.

## Evaluation
Measure task intent accuracy, clarification quality, reference resolution, correction recovery, unsupported-claim rate, false execution intent, false approval interpretation, user effort, response latency and Egyptian Arabic semantic quality. Benchmark across accents, noise, code-switching, ambiguous phrasing and long-running projects.

## Failure behavior
Low confidence → ask/qualify. Context conflict → surface conflict. Model unavailable → degraded response or explicit unavailability. Memory stale → disclose. Policy unavailable → no consequential handoff. Never silently select an alternate provider for restricted data.

## Acceptance
Demonstrate reliable stateful dialogue, accurate intent separation, context continuity, explicit uncertainty, natural Egyptian Arabic/code-switching, safe correction/cancellation, and zero unauthorized execution paths.
