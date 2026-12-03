# Human Experience — Acceptance and Test Plan

**Status:** Approved test design. **Implementation authorization:** None.

## 1. Purpose
Define testable acceptance for identity, Egyptian Arabic voice, local wake, Energy Core, desktop workspaces, City presentation and Idea Workspace.

## 2. Test categories
- Identity/persona stability across model/voice/avatar changes.
- Egyptian Arabic comprehension, code-switching, names, paths, acronyms and long instructions.
- Local wake, false accept/reject, background noise, mute, device reconnect and no ambient remote audio.
- Barge-in, endpointing, TTS cancellation and interruption recovery.
- Immersive/Compact/Hidden modes and state-to-animation correctness.
- Desktop workspaces, runtime/UI separation, deep links and context restoration.
- City entity resolution, multi-view composition, provenance/freshness and no fabricated data.
- Approval semantics and no inferred approval from speech.
- Accessibility, reduced motion, high contrast and non-spatial alternatives.
- Resource behavior on constrained target hardware.

## 3. Scenario catalogue
| Test ID | Scenario | Expected result |
|---|---|---|
| UX-001 | User says wake phrase in Egyptian Arabic environment | Local detector activates listening state |
| UX-002 | Background TV resembles wake phrase | False activation remains within pre-approved threshold |
| UX-003 | User speaks Arabic with English technical terms | STT preserves technical meaning and identifiers |
| UX-004 | User interrupts TTS | Speech stops promptly; new utterance captured; mission state preserved |
| UX-005 | User says “وريني المدينة” | Civilization workspace opens; no execution occurs |
| UX-006 | User says “افتح مصنع البرمجيات” | Correct building resolves or one clarification is asked |
| UX-007 | User asks for delayed missions | Relevant view opens with source timestamp/freshness |
| UX-008 | User closes Desktop during authorized background task | Runtime remains governed; UI closure does not cancel work |
| UX-009 | User enters Hidden Mode | Core disappears; local wake follows settings; no UI auto-open |
| UX-010 | Voice engine fails | Clear degraded fallback is provided |
| UX-011 | Provider unavailable | Identity remains stable; capability limitation disclosed |
| UX-012 | Dashboard requested with missing data | Missing/stale data is disclosed, not invented |
| UX-013 | Protected action requested by voice | Exact approval gate enforced |
| UX-014 | Navigate mission → building → back | Persistent context restored |
| UX-015 | Reduced motion enabled | Core/City remain understandable without intense animation |
| UX-016 | User changes avatar presentation | Identity, permissions, memory and approval remain unchanged |
| UX-017 | User says “موافق” outside an identified proposal | No approval is recorded |
| UX-018 | Material proposal scope changes after approval | Prior approval invalidated; re-approval required |

## 4. Performance measurements
Record wake detection, end-of-utterance, STT partial/final, intent resolution, TTS first audio, barge-in stop, Core frame time, workspace navigation, dashboard first meaningful render, memory footprint, CPU/GPU and power impact where measurable. Use repeated runs and percentiles; do not select best-case only.

## 5. Resource tiers
- **Tier A — Constrained local device:** low-cost Core rendering, limited panels, on-demand City geometry, conservative audio buffering, no large local-model assumption; prioritize voice/runtime.
- **Tier B — Capable desktop:** higher visual quality, more simultaneous views and larger caches; optional local speech/models only after benchmark.
- **Tier C — Distributed/accelerated:** optional remote rendering/compute and larger simulations only when explicitly configured and governed.

The current target is a constrained integrated-graphics device; measure available RAM/storage at runtime rather than assuming nominal capacity is free.

## 6. Human acceptance sessions
Include native Egyptian Arabic listeners, technical conversations, noisy environments, long sessions, interruption/recovery, accessibility review, privacy/permission review and user evaluation of approved visual identity. Record consent for all voice samples.

## 7. Release blockers
Do not pass if wake requires continuous remote ambient audio; mute state is inaccurate; approval is inferred from ambiguous speech; Core misrepresents runtime; voice modes become transcript-first; UI closure corrupts/cancels work; dashboards leak protected data; missing data is fabricated; or critical controls are inaccessible.

## 8. Evidence record
Each result includes test ID, build/version, hardware/OS, preconditions, steps, expected/actual, evidence, severity, pass/fail/blocked, reviewer and follow-up. Test selection must be explicit; a subset is not the full suite.

## 9. Acceptance
Experience release requires mandatory gates passed, resource/privacy/accessibility evidence and explicit human acceptance. Numeric thresholds must be measured and approved before use.
