# CAP-017 — Human Attention Management

**Status:** APPROVED DESIGN. **Implementation authorization:** None. **Primary owner:** Experience/Operations.

## Purpose
Respect the user's attention by controlling interruption, batching, notification urgency, quiet hours and focus preferences.

## Interfaces
Consumes notification events, user preferences, task criticality, quiet-hour schedule and channel availability. Produces delivery, defer, digest or suppress decisions.

## Policy
Urgency must be justified by consequence and deadline, not engagement incentives. The user controls channels, quiet hours and focus modes. Emergency override classes must be explicitly defined. No covert attention surveillance or emotional-state inference.

## Data and resources
Store notification category, reason, expiry, source, delivery status and preference version. Minimize behavioral history. Respect notification and device resource limits.

## Failures
Policy unavailable → suppress noncritical notifications; channel unavailable → queue or digest; stale deadline → re-evaluate; duplicate event → deduplicate.

## Acceptance
Quiet-hour compliance, urgency auditability, deduplication, digest behavior, user override, accessibility and no manipulative escalation.
