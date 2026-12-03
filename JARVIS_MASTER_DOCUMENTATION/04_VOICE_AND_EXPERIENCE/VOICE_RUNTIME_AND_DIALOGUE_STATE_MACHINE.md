# Dialogue, Context and Voice Runtime — Detailed State Machine

**Status:** Approved design. **Implementation authorization:** None.

## 1. Responsibilities
Receive text/speech; resolve user/session/device context; detect language and interaction mode; identify intent/entities; retrieve permitted context; distinguish question/correction/approval/stop; ask clarification; produce response plan; create proposal when appropriate; route approval to authoritative service; preserve continuity across visual modes and UI restarts.

## 2. Intent classes
Information, explanation, research, analysis, creative request, project/task request, mission proposal, approval, rejection, correction, cancellation/stop, navigation, visual presentation, status, preference/configuration, memory/context and emergency/safety. Classification is probabilistic; high-impact actions require explicit structured confirmation.

## 3. Approval language semantics
Examples:
- “ابحث عن...” — research request.
- “اقترح...” — proposal request.
- “جهز خطة...” — planning request.
- “نفذ...” — execution intent, still subject to scope and authorization.
- “موافق على الخطة...” — approval only for the identified proposal/version and scope.
- “وقف...” — stop/cancel intent with safe cancellation behavior.
- “وريني...” — presentation/navigation request, not execution approval.

The dialogue layer cannot issue approval itself. It passes an explicit user confirmation to the Approval Service, which binds the proposal version, action, scope, risk, resource estimate and validity.

## 4. Context layers
- Immediate turn: utterance, recent dialogue, corrections, unresolved references.
- Session: topic, active visual workspace, selected entity and interaction mode.
- Project: identity, goals, constraints, artifacts and decisions.
- Long-term memory: advisory preferences/experience under data policy.
- Operational: authoritative mission, approval, audit and service state from owning services.
Never merge these into one untyped prompt blob. Preserve source, timestamp, confidence, access policy and authority class.

## 5. Context resolution
Resolve references through selected entity, active view, current topic and recent explicit references. If one high-confidence referent exists, use it. If materially different referents remain, ask one focused clarification. Do not infer a target when ambiguity changes the action or result.

## 6. State machine
IDLE → CAPTURING → UNDERSTANDING → CLARIFICATION_REQUIRED or RESPONDING → MISSION_PROPOSAL → AWAITING_APPROVAL → HANDOFF → VERIFYING → COMPLETED/FAILED/CANCELLED. Additional states include INTERRUPTED and RECOVERING. All transitions carry actor, timestamp, correlation ID, prior/new state and reason. A mission status is obtained from the Mission Engine, not inferred from dialogue.

## 7. Mission boundary
A turn may produce direct answer, visual navigation, draft artifact, mission proposal or authorized mission command. Dialogue runtime never executes the mission itself; it submits structured requests to owning services and reports returned status.

## 8. Retention and correction
Preserve explicit user corrections and scoped decisions with provenance. Avoid unnecessary retention of transient/sensitive content. Users can inspect/correct memory. Advisory memory never overrides current explicit user instructions, policy or approval. Past preferences are not consent for new actions.

## 9. Failure behavior
Context unavailable → use immediate/session context and disclose material limits. Low intent confidence → ask. Invalid approval reference → reject protected action. Operational service unavailable → never claim success. Context conflict → surface. Partial session restore → restore safe subset and disclose missing context.

## 10. Acceptance
Accurate reference resolution; clear navigation/execution distinction; version-bound approval; context continuity across modes; authoritative operational status; interruption/cancellation recovery; and no dialogue-to-tool bypass.
