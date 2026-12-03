# Optional Voice Identity and Speaker Recognition — Privacy-Preserving Design

**Status:** Explored capability; pending explicit user decision. **Not a locked requirement.**  
**Implementation authorization:** None. **Sensitive-data warning:** Voiceprints and speaker embeddings may be biometric/personal data.

## 1. Purpose
Explore whether JARVIS may optionally distinguish the authorized primary user from other speakers to support personalized addressing, profile selection, device handoff or protection against accidental commands. This is a separate feature from wake-word detection, speech recognition and authentication.

## 2. Strict separation of functions
- **Wake-word detection:** detects a local activation phrase; does not identify who spoke.
- **Speech recognition (STT):** converts audio to text; does not prove speaker identity.
- **Speaker recognition:** estimates whether audio resembles an enrolled voice profile; probabilistic and fallible.
- **Authentication:** establishes identity through an approved authentication mechanism.
- **Authorization:** determines what the authenticated principal may do.
A speaker match must never itself grant permissions or authorize a consequential action.

## 3. Optional operating modes
Possible modes for future user decision:
- Disabled (default until explicitly enabled).
- Local-only personalization hint (non-security use; no external transfer).
- Multi-speaker labeling for an explicitly enabled shared environment.
- Stronger identity verification using a separate approved factor; voice alone is not sufficient for high-impact actions.

These modes are proposals, not current product commitments. No enrollment or profile collection is permitted until the user explicitly selects a mode and approves the data handling.

## 4. Enrollment and consent
Enrollment requires clear opt-in, purpose explanation, capture preview, ability to cancel, profile naming chosen by the user, and a deletion path. Do not enroll by passively harvesting conversation audio. Do not infer identity from a single utterance. Provide a way to re-enroll or disable when voice changes.

## 5. Privacy and data minimization
Prefer local processing and on-device storage. If local processing is not feasible, do not silently send raw audio or voice embeddings to a hosted provider. Record the exact data types, purpose, storage location, retention, encryption, access scope, transfer destination and deletion behavior. Voice profiles are separate from ordinary conversation memory and are not used for model training without explicit consent.

## 6. Accuracy, bias and failure behavior
Speaker recognition can fail due to noise, illness, emotion, microphone changes, accent, aging, replay or adversarial imitation. Evaluate false accept and false reject rates across consented, representative samples. Unknown/ambiguous speaker → treat as unidentified. Never downgrade authorization requirements after a positive match. For shared rooms, do not expose private context based solely on a speaker guess.

## 7. Security controls
Use anti-replay/liveness measures only if technically validated; disclose limitations. Voice recognition is not a substitute for OS account security, device trust, MFA or explicit approval. High-impact actions require normal authentication, policy and scoped approval. Prevent profile poisoning, replay and cross-user profile confusion.

## 8. User controls
Provide inspect, pause, disable, delete, export and re-enroll controls. Explain whether a match was used and what it affected. Revocation must invalidate derived profiles and caches according to retention policy; deletion receipts must disclose backups or processor copies that cannot immediately be removed.

## 9. Acceptance criteria if later approved
- Explicit opt-in and reversible enrollment.
- Local-only processing unless a separately approved transfer exists.
- Measured false-accept/false-reject rates on representative consented data.
- No speaker-match permission elevation or approval bypass.
- Unknown speaker safe behavior.
- Profile access, export and deletion controls.
- No covert recording or passive enrollment.
- Accessibility and shared-environment privacy tests.

## 10. Open decision
The user has explored optional voice identity/user recognition but has not locked this feature. Keep it disabled and unimplemented until a separate explicit decision selects the intended use, mode and privacy boundary.
