# CAP-008 — Personal Operating System

**Status:** APPROVED DESIGN SCOPE. **Implementation authorization:** None. **Primary owner:** Personal Operations.

## Purpose
Help the user organize goals, projects, commitments, routines, priorities and reviews in a user-controlled system.

## Interfaces
Consumes natural-language capture, approved calendar/task connectors, project records and user preferences. Produces structured goals, projects, commitments, plans, reminders and review proposals.

## Data
Owner, purpose, horizon, timezone, source, status, success evidence, sensitivity, recurrence, reminder policy and change history. Preserve local-time intent and UTC instant.

## Governance
Do not silently create consequential commitments, send messages, book/cancel, purchase, apply, publish or contact others. Ask before changing dates, priorities or scope. No coercive productivity scoring or sensitive-state inference.

## Resource model
Reminder queue, connector quotas, local storage and human-attention budget. Notifications obey quiet hours and priority preferences.

## Failures
Timezone ambiguity → clarify; duplicate event → reconcile; connector revoked → stop sync; missed reminder → report accurately; conflicting commitments → propose options, do not choose silently.

## Acceptance
Timezone/DST tests, recurring event behavior, conflict resolution, reminder policy, connector revocation, export/deletion and user override.
