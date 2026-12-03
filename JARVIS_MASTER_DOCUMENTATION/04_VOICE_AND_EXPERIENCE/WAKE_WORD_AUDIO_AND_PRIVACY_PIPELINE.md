# Local Wake Word and Audio Pipeline — Detailed Specification

**Status:** Local wake-word approved. **Implementation authorization:** None.  
**Owner:** Voice Runtime. **Dependencies:** OS microphone permissions, audio device layer, STT/TTS adapters, dialogue runtime and privacy governance.

## 1. Logical pipeline
Microphone → audio capture → local wake detector/VAD → session/listening state → STT → intent/context → policy/approval classification → response planner → TTS → audio output. Implementations may combine stages, but boundaries, data handling and failure behavior must remain testable.

## 2. Local wake-word
Wake detection runs locally. Default path must not send continuous raw microphone audio to remote providers. Provide sensitivity configuration, false-accept/reject measurement, local mute/disable, readiness state and optional push-to-talk fallback. Wake event logs do not store raw audio by default.

## 3. Audio capture
Manage device discovery/selection, sample-rate/channel negotiation, buffering, disconnect/reconnect, echo cancellation where appropriate, noise suppression, input gain, audio focus and output feedback. A disconnected microphone must never be shown as active listening.

## 4. VAD and endpointing
Detect speech start/end, pauses, continuous speech, noisy conditions, interruptions and streaming partial segments. Endpointing must tolerate natural Egyptian pauses and technical dictation. VAD detects acoustic activity; it is not semantic intent or consent.

## 5. Runtime states
DISABLED, INITIALIZING, ARMED_LOCAL, WAKE_DETECTED, LISTENING, PROCESSING, SPEAKING, MUTED, DEVICE_UNAVAILABLE and DEGRADED. State transitions are observable and consistently reflected in the Core, accessibility labels and diagnostics.

## 6. Privacy boundaries
- No continuous remote ambient audio by default.
- Remote STT receives only the active utterance under configured disclosure and policy.
- Retention is explicit and configurable; ambient audio is not retained by default.
- Debug audio capture is opt-in and time-bounded.
- OS microphone permission and application mute are both respected.
- Sensitive audio/transcripts follow data classification and retention.
- No provider fallback may silently expand audio transfer.

## 7. Streaming and latency
Measure wake detection, VAD endpointing, STT first partial/final, intent/context, TTS first audio and end-to-end response start. Measure barge-in stop latency separately. Optimize perceived responsiveness without sacrificing reliable endpointing or privacy.

## 8. Failure behavior
| Failure | Required behavior |
|---|---|
| Wake engine unavailable | Offer push-to-talk/manual activation; show degraded state |
| Microphone disconnected | Stop listening state and notify |
| False wake | Cancel gracefully; do not launch mission |
| STT unavailable | Ask user to retry or use text input |
| Network lost | Use eligible local components or disclose limitation |
| TTS unavailable | Fall back to text/visual notification |
| Audio device changed | Re-negotiate and verify before resuming |
| Mute enabled | Stop capture and confirm muted state |

## 9. Security
No raw audio in general logs. Audio buffers are bounded and cleared according to retention rules. Device permissions are least-privilege. Wake-word model updates require integrity/license checks. Voice samples for benchmarks require consent.

## 10. Acceptance
Local wake operation; no continuous remote ambient path; accurate microphone/mute state; measured false activation; independently failing stages; reliable barge-in; privacy controls; and recovery after device/network/provider failure.
