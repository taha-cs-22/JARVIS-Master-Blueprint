# Wake Word, Audio Pipeline and Privacy

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

## Wake word
Local wake-word detection is the locked direction. Audio for wake detection remains on-device by default. Wake phrase, sensitivity, false-accept/false-reject behavior, and microphone controls are user-visible and configurable.

## Pipeline
Microphone capture → local VAD → wake-word detector → bounded audio buffer → STT adapter → transcript confidence → dialogue runtime → response generation → TTS adapter → output device. Each stage exposes health, latency, cancellation, and privacy state.

## Privacy modes
Microphone muted; wake-word only; active conversation capture; explicit recording/transcription retention choice. A visible/audible indicator communicates active capture where UI mode permits. Hidden mode still respects hardware mute and privacy controls.

## Failure handling
If wake detection or STT is unavailable, do not silently enable cloud listening. Offer an explicit alternative input. Audio buffers have strict retention and are cleared after use unless the user explicitly saves a recording.

## Acceptance
False wake tests in realistic environments; Egyptian Arabic wake phrase robustness; CPU/RAM/latency budget; microphone permission denial; mute behavior; no unintended network egress; and interruption recovery.
