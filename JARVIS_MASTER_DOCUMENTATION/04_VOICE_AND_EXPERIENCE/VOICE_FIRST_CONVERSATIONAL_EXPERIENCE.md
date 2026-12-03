# Voice-First Conversational Experience

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

Interaction: local wake → listen → transcribe/understand → clarify → co-reason → propose → user decision → approved work packages → gated execution → outcome summary.

Egyptian Arabic is first-class; natural Arabic/English code-switching is expected. Preserve code identifiers and technical tokens. Delivery is cinematic but clear. States: idle, wake, listening, transcribing, thinking, clarifying, proposing, awaiting approval, executing approved work, speaking, interrupted, degraded, offline.

Support barge-in, stop, repeat, clarify, pause, cancel proposal, and safe resume. Distinguish stopping speech from cancelling an operation; reconcile operation state before retry. Provide captions/transcripts, keyboard fallback, adjustable speech rate/volume, reduced motion, contrast, and non-audio status. Voice failure must not lock out the user.
