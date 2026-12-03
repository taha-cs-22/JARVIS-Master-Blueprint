# CAP-020 — Temporal Intelligence

**Status:** APPROVED DESIGN. **Implementation authorization:** None. **Primary owner:** Data/Operations.

## Purpose
Represent when facts were true, when they were recorded, when they were learned, and when commitments or schedules are intended to occur.

## Time model
Use UTC instants for machine ordering plus original timezone and local wall-clock intent. Separate event time, ingestion/record time, valid-from/to, deadline, recurrence and review time. Preserve precision and source clock uncertainty.

## Interfaces
Consumes events, commitments, source timestamps, calendar connectors and temporal graph relations. Produces as-of queries, timelines, deadline/reminder proposals, temporal conflict detection and history comparisons.

## Governance
Do not silently reinterpret historical facts after timezone or calendar changes. Ambiguous local time during DST requires explicit resolution. Connector data remains scoped.

## Failures
Clock skew → mark uncertain; timezone missing → do not assume; recurrence conflict → ask; late event → preserve original event time and ingestion time.

## Acceptance
Timezone/DST tests, temporal query correctness, late-arriving event handling, recurrence, audit timestamps and historical truth preservation.
