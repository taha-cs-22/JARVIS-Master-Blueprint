# Voice Runtime and Dialogue State Machine

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

## Core interaction
Voice is the primary interface. Text is a supporting channel for artifacts, review, accessibility, and precise editing—not the required command syntax. The user can speak naturally in Egyptian Arabic, English, or a mixed register.

## Dialogue states
Idle/Hidden Listening → Wake Candidate → Wake Confirmed → Capture → Transcription Partial → Intent/Context Resolution → Clarification or Response → Planning Proposal → Awaiting Approval → Approved Work → Execution Updates → Completion Review → Return to Listening. Error, cancellation, mute, and privacy states are reachable from every relevant stage.

## Turn-taking
Support barge-in, interruption, pause/resume, endpoint detection, short backchannels, clarification, and explicit cancellation. TTS stops promptly when interrupted. Never treat an uncertain transcript as a high-impact command.

## Conversation context
Track current topic, references, unresolved questions, user corrections, active mission, and relevant artifacts. Context expiration and cross-session carryover follow the memory and privacy policies. Ask only when ambiguity changes the action or answer materially.

## Planning and execution
Conversational ideation may produce drafts. Delegation and consequential execution require a clear proposal and explicit approval. A casual "sounds good" is not sufficient if target/action/scope is ambiguous.

## Acceptance
Egyptian Arabic mixed-language tests; noise and interruption; false wake; speech correction; cancellation; ambiguous action; approval; provider outage; and voice/text parity.
