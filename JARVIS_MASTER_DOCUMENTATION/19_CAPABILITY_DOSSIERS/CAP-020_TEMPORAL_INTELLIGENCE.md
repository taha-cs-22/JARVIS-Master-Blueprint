# CAP-020 — Temporal Intelligence

**Status:** Approved design. **Implementation authorization:** None.  
**Owner:** Temporal and Planning Services. **Dependencies:** Personal OS, mission engine, context continuity, knowledge graph and event bus.

## Mission
Represent time correctly across conversations, commitments, projects, events, deadlines, recurring schedules, historical facts and future scenarios. Temporal reasoning must preserve uncertainty and distinguish when something happened from when JARVIS learned it.

## Time model
Store canonical UTC instant where applicable, original timezone/offset, local wall-clock expression, calendar, recurrence rule, precision, source, observed/recorded time, valid-time interval, confidence and ambiguity. Date-only values remain date-only; do not invent a time. Distinguish event time, ingestion time, deadline, scheduled time and forecast horizon.

## Natural-language resolution
Resolve “tomorrow”, “next week”, “tonight”, recurring dates and relative deadlines using the user's current timezone and authoritative current time. If timezone or reference date is unknown, ask. For ambiguous expressions such as “next Friday”, preserve interpretation and clarify when consequential.

## Commitments and schedules
Differentiate intention, proposal, confirmed commitment, external calendar event and inferred suggestion. Recurrence changes, daylight-saving transitions, holidays and time-zone changes must be explicit. External calendar writes require connector scope and approval.

## Temporal knowledge
Knowledge Graph stores valid-time and transaction-time history. Corrections supersede but do not erase prior records. Forecasts are labeled as estimates. Deadlines and reminders have source and confidence.

## Failure behavior
Timezone unknown → ask. DST ambiguity → present alternatives. Stale schedule → refresh. Clock unavailable → disable relative-time action. Conflicting commitments → surface conflict.

## Acceptance
Correct timezone conversion, date-only preservation, recurrence handling, DST tests, temporal provenance, conflict surfacing and no unauthorized calendar mutation.
