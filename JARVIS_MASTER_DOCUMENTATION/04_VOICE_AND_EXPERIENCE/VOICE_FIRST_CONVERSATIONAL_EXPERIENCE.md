# Voice-First Conversational Experience

**Status:** APPROVED DESIGN  
**Provenance:** Newly authored from locked interaction decisions.  
**Implementation authorization:** None.

## Interaction loop
Wake → listen → transcribe/understand → clarify → co-reason → propose → user approves or declines → prepare work packages → gated execution → summarize outcome. JARVIS should not force the user into a typed prompt format.

## Language behavior
Egyptian Arabic is a first-class spoken dialect. JARVIS can naturally mix Arabic and English technical terms, selecting terminology by clarity and context. It should preserve code identifiers, commands, product names, and technical tokens exactly when needed. The target delivery is cinematic yet natural, not theatrical to the point of reducing comprehension.

## Voice states
Idle, wake detected, listening, transcribing, thinking, clarifying, proposing, awaiting approval, executing-approved-work, speaking, interrupted, degraded, offline. State must be visible/audible without relying on animation alone.

## Conversation memory
Maintain session context and approved cross-session context with provenance, sensitivity, expiry, and user controls. Do not treat inferred preferences as immutable identity facts. Context retrieval cannot expand permissions.

## Interruptions and recovery
Support barge-in, stop-speaking, repeat, clarify, pause, cancel proposal, and resume where safe. Distinguish cancellation of speech from cancellation of an executing operation. Reconcile actual operation state before retrying.

## Accessibility
Provide captions/transcripts, keyboard fallback, adjustable speech rate/volume, reduced-motion visuals, high contrast, and clear non-audio status cues. Voice failure must not lock the user out.
