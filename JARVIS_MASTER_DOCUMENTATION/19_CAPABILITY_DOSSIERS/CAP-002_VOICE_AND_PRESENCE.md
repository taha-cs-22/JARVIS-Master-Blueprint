# CAP-002 — Voice and Presence

**Status:** Approved design. **Implementation authorization:** None.  
**Owner:** Voice Experience and Runtime. **Dependencies:** Local wake-word, audio privacy, STT/TTS adapters, visual engine, accessibility, resource scheduler.

## Mission
Make JARVIS feel continuously available through a privacy-respecting voice interface and a clear visual presence that adapts to the user's context without changing the assistant's identity or authority.

## Voice requirements
Egyptian Arabic is first-class, with natural English technical terminology and code-switching. Delivery target is cinematic but intelligible, composed and responsive. One default persona/voice is the initial baseline; future personas may be supported as presentation/voice profiles while sharing one governed identity, memory and permission system.

## Audio pipeline
Local wake-word → authorized capture → VAD/endpointing → STT → dialogue/context → response planning → TTS → playback/interruption. Each stage exposes state, errors, latency and privacy classification. Wake-word is local. External audio processing requires configured disclosure and policy; no hidden audio egress.

## Locked visibility modes
- Immersive: large central purple holographic Energy Core.
- Compact: small floating circular Energy Core in a screen corner.
- Hidden: no visible UI while the authorized background runtime and local wake-word continue; never auto-open the window.

These modes are locked and must not be replaced or reinterpreted without an explicit user decision.

## Adaptive presentation forms
Energy Core, Holographic Avatar (inspired by supplied visual reference), and Hybrid may be selected smoothly based on context, task, attention, user override and resources. This selector changes only presentation. It cannot change identity, persona, voice authority, memory, permissions, autonomy or approval.

## Operational presence
Visual/audio signals represent runtime events such as listening, thinking, speaking, clarification, approval required, approved work, paused, verifying, completed or degraded. The UI must consume authoritative status and never invent active work or success.

## Privacy and accessibility
Microphone indicators, capture controls, mute, device selection, captions, transcript access, keyboard alternatives, reduced motion, screen reader labels and non-color cues are required. Hidden mode must respect privacy and notification settings.

## Resource behavior
Audio interaction and runtime safety outrank avatar detail and ambient effects. Degrade animation, resolution, shadows and background simulation before reducing voice responsiveness. Support compact and low-resource modes.

## Acceptance
Validate wake-word locality, capture/egress controls, Egyptian Arabic benchmark, barge-in, locked visibility modes, adaptive presentation separation, user override, hidden-mode behavior, accessible state cues and resource degradation.
