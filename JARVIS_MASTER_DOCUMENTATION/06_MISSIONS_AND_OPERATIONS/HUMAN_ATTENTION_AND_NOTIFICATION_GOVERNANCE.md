# Human Attention and Notification Governance

**Status:** APPROVED DESIGN SCOPE. **Implementation authorization:** None.

## Objective
Treat human attention as a scarce resource. JARVIS should communicate at the right level of urgency, batch routine updates, and preserve the user's ability to focus.

## Notification classes
Critical safety/security event; approval request; mission blocker; time-sensitive commitment; meaningful completion; routine progress; discovery suggestion; ambient city event. Each class has severity, urgency, expiry, channel, quiet-hour behavior, and escalation rule.

## Delivery policy
- Critical events interrupt only when the configured policy permits and the evidence threshold is met.
- Approval requests are concise and identify exact action, target, data, risk, and expiry.
- Routine progress is batched or shown on demand.
- Discoveries are ranked by relevance, confidence, expected value, and interruption cost.
- Duplicate or superseded notifications are collapsed.
- Rejected or expired items are not repeatedly resurfaced without material change.

## User controls
Quiet hours, do-not-disturb, channel preferences, urgency thresholds, digest cadence, per-project muting, and emergency override rules. Voice and visual notifications must have equivalent accessible alternatives.

## Attention budget
Estimate interruption load rather than claiming to measure cognitive state. Do not use webcam, microphone, keystroke, or behavioral surveillance to infer attention. User override always wins except narrowly defined, user-approved safety policies.

## Acceptance
Measure duplicate rate, false urgency, time-to-notice critical items, unnecessary interruptions, and user-reported usefulness. Every notification explains why it was surfaced and how to mute or defer it.
