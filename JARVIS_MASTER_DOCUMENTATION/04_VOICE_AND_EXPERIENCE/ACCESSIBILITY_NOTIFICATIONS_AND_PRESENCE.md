# Accessibility, Notifications and Presence — Detailed Specification

**Status:** Approved design baseline. **Implementation authorization:** None.

## 1. Accessibility principles
Never communicate critical state through color alone. Provide accessible names/status descriptions, keyboard navigation, OS accessibility integration, reduced motion, readable contrast, scalable text, predictable focus order, screen-reader semantics, captions/transcripts, non-audio alternatives and reachable Compact controls. City has structured list/table alternatives.

## 2. Presence model
Presence describes interaction availability, not consciousness. States may include Ready, Listening Locally, Processing, Speaking, Waiting for User, Waiting for Approval, Background Active, Degraded, Offline, Muted and Unavailable. Presence derives from authoritative runtime/audio state. It must not imply monitoring when microphone access is disabled.

## 3. Notification classes
Critical safety/security; approval request; mission blocked; mission completed; delivery ready; provider/service degraded; resource threshold; scheduled summary; discovery/proactive suggestion; informational event. Each record has ID, category/severity, source, timestamp, related entity/mission, user action required, expiry/persistence, delivery channel and acknowledgement state.

## 4. Notification policy
Critical notifications may be persistent if user-configured. Approval requests state exact action and scope. Routine events are grouped. Proactive suggestions must not become repeated interruptions. Hidden mode does not disable OS privacy indicators. Content respects lock-screen/privacy settings. Clicking opens related entity without changing state.

## 5. Background presence
When Desktop closes, only authorized runtime behavior continues. Wake-word follows microphone/OS permissions. Critical notifications use configured channels. No hidden audio capture. UI closure neither approves nor cancels work. Runtime shutdown is separate and explicit.

## 6. User controls
Microphone mute; wake enable/disable; voice output volume; quiet hours; notification categories; reduced motion; Compact placement; Hidden Mode; background runtime status; session privacy/retention. Presentation preferences are distinct from security permissions.

## 7. Accessibility across modes
Immersive, Compact and Hidden all retain an accessible path. Hidden mode can use user-configured audio/OS notifications without revealing sensitive content. Critical controls remain keyboard/screen-reader accessible when UI is shown. No task requires color, precise pointer movement, hearing, speech or spatial navigation alone.

## 8. Acceptance
Critical states perceivable without color/audio alone; user controls available in every mode; notifications scoped and non-deceptive; background behavior respects privacy; and accessibility tested with assistive technologies.
