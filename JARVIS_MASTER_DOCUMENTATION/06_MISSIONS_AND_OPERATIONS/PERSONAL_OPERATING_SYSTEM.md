# Personal Operating System

**Status:** APPROVED DESIGN SCOPE. **Implementation authorization:** None.

A user-directed layer for goals, projects, commitments, routines, learning, personal knowledge, and cross-device continuity. It coordinates information and proposals; it does not attempt to control the user's life.

## Domains
Goals and priorities; project portfolio; task and commitment tracking; calendar integration; notes and knowledge; learning plans; routine templates; decision records; resource/attention budgets; and personal archives.

## Canonical objects
Goal, outcome, project, commitment, task, routine, note, decision, review, and context package. Each object has owner, source, timestamps, status, sensitivity, relationships, and retention policy.

## Planning model
Capture → clarify → relate to goals → estimate effort/dependencies → propose plan → user confirms → track → review → adjust. The user can override priority, postpone, archive, or delete according to data policy. Recommendations explain trade-offs and do not silently reschedule commitments.

## Integrations
Calendar, email, files, task managers, and devices are optional connectors with explicit scopes. Read and write permissions are distinct. A connector outage cannot cause silent data loss or duplicate actions. Imported data remains attributable to its source.

## Boundaries
No unsolicited messaging, calendar changes, purchases, or commitments. No covert productivity scoring. No assumption that all life domains should be optimized. The user decides what to track.

## Acceptance
Conflict detection, duplicate prevention, offline queue behavior, transparent sync status, export, correction, deletion, and recovery are tested. Every externally visible write requires scoped approval.
