# CAP-002 — Voice and Presence

**Status:** APPROVED DESIGN. **Implementation authorization:** None. **Primary owner:** Experience Runtime.

## Purpose
Provide the first-class spoken interaction channel, local wake-word, speech recognition/synthesis, and visual presence.

## Locked decisions
Wake word is local. Egyptian Arabic dialect is first-class, with cinematic delivery and adaptive technical terminology. Visibility modes remain Immersive, Compact and Hidden. Presentation identities are Energy Core, Holographic Avatar and Hybrid; adaptive switching affects presentation only.

## Interfaces
Wake detector → audio capture → VAD/endpointing → STT → conversation runtime → TTS → audio output. UI presence consumes runtime read models; it does not own session authority.

## Dependencies and data
Audio device gateway, local wake engine, STT/TTS adapters, conversation state, accessibility profile, device trust and resource manager. Audio/transcripts are sensitive personal data; minimize retention and provider transfer.

## Security and authority
Wake detection is not authentication. Sensitive actions require separate principal verification and explicit approval. Hidden mode cannot auto-open UI. No voice or avatar change may alter identity, permissions, memory or autonomy.

## Resource model
Measure CPU/RAM, audio latency, STT/TTS delay, false accept/reject, model cost and UI frame time. Voice takes priority over optional visuals.

## Failures
Mic unavailable → disclose and offer approved alternative; STT uncertain → confirm; TTS fails → text fallback only if visibility preference allows; wake false positive → no consequential action.

## Acceptance
Dialect benchmark, wake privacy, false-positive tests, interruption, device switch, reduced-motion/accessibility, hidden-mode behavior and voice-to-approval separation.
