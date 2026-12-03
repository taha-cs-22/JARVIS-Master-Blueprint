# CAP-017 — Human Attention Management

**Status:** Approved design. **Implementation authorization:** None.  
**Owner:** Personal OS and Experience. **Dependencies:** Temporal Intelligence, notification service, context continuity and accessibility.

## Mission
Protect the user's attention and cognitive bandwidth by making interruptions, workload and focus boundaries visible and controllable. The system should reduce noise, not maximize engagement or dictate how the user spends time.

## Scope
User-defined focus sessions, quiet windows, interruption classes, notification batching, context-switch visibility, meeting/task transition support, workload summaries, recovery reminders and attention preference controls.

## Interruption policy
Classify notifications by user-defined urgency, source, context and time. Critical alerts must be explicitly configured; model-inferred urgency alone cannot override quiet mode. Allow defer, batch, mute, allowlist and emergency override. Explain why an interruption was delivered.

## Focus model
A focus session records start/end, selected objective, permitted interruption classes, optional timer and user status. It does not monitor keystrokes, webcam, microphone or private activity unless separately authorized. Do not infer productivity or emotional state from ambient signals.

## Human agency and privacy
No manipulative streaks, shame, hidden productivity score, dark patterns or engagement optimization. The user can pause, delete or change settings immediately. Sensitive personal context is not used for attention scoring.

## Failure behavior
Uncertain urgency → defer/batch. Notification service unavailable → preserve settings. Conflicting quiet/focus policy → apply explicit user-defined precedence. Context missing → do not interrupt based on speculation.

## Acceptance
User-controlled policies, explainable delivery, low-noise batching, immediate override, no covert monitoring, accessible controls and no unauthorized external action.
