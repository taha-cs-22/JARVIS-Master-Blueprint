# Temporal Intelligence and Time Model

**Status:** APPROVED DESIGN SCOPE. **Implementation authorization:** None.

## Purpose
Provide coherent time reasoning across conversations, commitments, events, evidence, versions, forecasts, and distributed devices.

## Time dimensions
- **Event time:** when something happened in the world.
- **Record time:** when JARVIS learned or stored it.
- **Valid time:** interval during which a fact applies.
- **Transaction time:** interval during which a record version was authoritative.
- **Deadline time:** user-defined due time and timezone.
- **Forecast horizon:** period a prediction addresses.

Store UTC instants plus original timezone/offset and user-facing local representation. Date-only values remain date-only; never invent a time. Preserve daylight-saving and timezone database version where relevant.

## Temporal reasoning
Resolve relative expressions against explicit locale/time context. Distinguish past, current, planned, recurring, and hypothetical events. Detect overlaps, stale facts, impossible ordering, and changed commitments. Use event sourcing or temporal snapshots where auditability requires it.

## Rules
Never rewrite historical facts when a correction arrives; append a correction/supersession with provenance. Forecasts are not events. A reminder is not a completed task. Unknown timezone or ambiguous date requires clarification before consequential scheduling.

## Acceptance
Test timezone shifts, daylight-saving transitions, recurrence exceptions, date-only records, late-arriving evidence, corrections, hypothetical branches, and cross-device clock skew.
