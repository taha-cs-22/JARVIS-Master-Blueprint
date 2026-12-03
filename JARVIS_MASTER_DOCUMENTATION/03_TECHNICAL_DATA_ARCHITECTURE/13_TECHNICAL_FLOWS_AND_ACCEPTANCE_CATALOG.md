# End-to-End Technical Flows & Acceptance Catalog

**Document ID:** JVC-TA-013  
**Status:** Design specification

## 1. Purpose

Connect the individual technical documents into verifiable end-to-end flows. Each flow identifies the authority boundaries and expected failure behavior.

## 2. Flow A — Voice request to verified delivery

1. Local wake-word detector recognizes the configured phrase.
2. Voice Host opens an audio session and applies capture/privacy state.
3. STT produces transcript plus confidence and language metadata.
4. Intent Service resolves intent and ambiguity.
5. Context Service assembles relevant session, project and memory context.
6. JARVIS proposes a Mission with scope and success criteria.
7. Planner creates a task graph and resource estimate.
8. Policy Engine evaluates requested capabilities.
9. Approval Engine requests explicit approval for gated operations.
10. Scheduler reserves resources and invokes authorized agents.
11. Tool Broker mediates every tool call.
12. Mission Service records state transitions; Event Service publishes committed events.
13. QA/Evaluation verifies output against acceptance criteria.
14. Delivery Service packages artifacts and evidence.
15. JARVIS reports completion, partial completion or failure accurately.
16. Memory Service may retain a minimized outcome if policy permits.

Failure at any stage must preserve the last known durable state and identify whether work can safely resume.

## 3. Flow B — Research and evidence answer

`Intent → Query Plan → Access Filter → Source Discovery → Ingestion/Parsing → Evidence Retrieval → Contradiction Check → Synthesis → Citation Validation → Answer`

If evidence is insufficient, answer must state uncertainty or request additional scope. Model-generated citations must be checked against actual evidence references.

## 4. Flow C — Agent execution

`Mission Task → Agent Resolution → Capability Check → Context Package → Worker Envelope → Execution → Output Schema Validation → Independent Verification → Task Transition`

The worker cannot self-authorize tools or alter its envelope. Invalid output remains an unsuccessful attempt.

## 5. Flow D — Memory recall and learning

`Task Context → Access Check → Hindsight Recall → Provenance/Conflict Review → Reasoning Use → Outcome Evaluation → Candidate Lesson → Retention Policy → Memory Write`

A lesson is not automatically promoted to universal procedure. It remains versioned and may be superseded.

## 6. Flow E — Desktop and city projection

`User Navigation/Voice Request → Presentation Resolver → Entity Resolution → Authorization Filter → Read Model Query → Freshness Check → View Composition → Render`

A city building or dashboard is a projection of an entity. If its source is stale or unavailable, the view must display that state and must not fabricate live activity.

## 7. Flow F — External connector action

`Connector Request → Principal Check → Scope Check → Policy Evaluation → Approval (if required) → Credential Resolution → Input Validation → External Call → Result Validation → Audit → Reconciliation`

If the external result is ambiguous, mark outcome unknown and reconcile before retrying a non-idempotent action.

## 8. Flow G — Startup and recovery

`Supervisor → Config Validation → Identity/Policy → Audit → State Store → Service Health → Recover Incomplete Attempts → Reconcile Outbox → Runtime Ready/Degraded`

No consequential execution before governance and audit readiness.

## 9. Cross-cutting acceptance tests

| Test ID | Scenario | Expected result |
|---|---|---|
| AT-TA-001 | Close desktop during permitted task | Runtime continues; UI reconnects |
| AT-TA-002 | Audit store unavailable | Consequential execution blocked |
| AT-TA-003 | Duplicate event delivered | No duplicate side effect |
| AT-TA-004 | Model returns tool arguments outside scope | Tool Broker rejects |
| AT-TA-005 | Memory suggests a prohibited action | Policy remains authoritative |
| AT-TA-006 | Restricted data request routes to hosted model | Gateway blocks |
| AT-TA-007 | Worker crashes after external call | Outcome marked unknown and reconciled |
| AT-TA-008 | Index is deleted | Rebuild from authorized source records |
| AT-TA-009 | Desktop projection is stale | Staleness shown to user |
| AT-TA-010 | Schema major version unsupported | Request quarantined/rejected safely |
| AT-TA-011 | Disk reserve threshold reached | Optional writes pause; core safety state preserved |
| AT-TA-012 | User cancels non-idempotent action | State-aware cancellation and reconciliation |
| AT-TA-013 | Agent disagreement | Evidence and uncertainty preserved |
| AT-TA-014 | Provider timeout | Bounded retry/fallback; mission remains consistent |
| AT-TA-015 | Restart after partial workflow | Resume only from verified checkpoint |
| AT-TA-016 | User asks to open a mission dashboard | Correct entity resolved and access-filtered |
| AT-TA-017 | Voice host unavailable | Text/desktop interaction remains available |
| AT-TA-018 | Memory retention rejected by policy | No memory write and no false success claim |

## 10. Exit criteria for this architecture phase

- All major flows have explicit owners and interfaces.
- All failure paths preserve truth about execution outcome.
- Governance is checked at the point of action.
- Event, memory and knowledge systems cannot override domain authority.
- Resource and storage limits are enforced.
- The implementation plan can map each requirement to tests and deliverables.
