# Personal Operating System — Goals, Projects and Commitments

**Status:** APPROVED DESIGN SCOPE. **Implementation authorization:** None.

## 1. Purpose
A user-controlled operational layer for goals, projects, routines, commitments, priorities, and follow-through. It assists with planning and continuity without becoming coercive, silently changing commitments, or optimizing for engagement.

## 2. Core objects
Goal: desired outcome, owner, horizon, success evidence, constraints. Project: bounded body of work with milestones, artifacts, risks, and status. Commitment: time-bound event or promise with timezone and source. Routine: repeatable user-approved pattern. Review: periodic reflection and user-controlled adjustment.

## 3. Planning loop
Capture naturally in conversation → clarify intent/date/priority → propose structured item → confirm consequential commitments → schedule reminders within notification policy → monitor only permitted progress → surface conflicts → propose changes → ask before modifying.

## 4. Time semantics
Store UTC instants plus original timezone and local wall-clock intent. Recurrence must handle daylight-saving/timezone changes and skipped/ambiguous local times. Preserve event time separately from ingestion/record time.

## 5. Boundaries
No automatic emails, purchases, bookings, cancellations, applications, publishing, or contacting other people. Reminders can be scheduled only within user-approved settings. Do not infer health, emotional state, or sensitive personal traits from productivity signals.

## 6. Acceptance
Test duplicate commitments, conflicting calendar items, timezone changes, missed reminder, notification quiet hours, deletion/export, and explicit rejection of a proposed change.
