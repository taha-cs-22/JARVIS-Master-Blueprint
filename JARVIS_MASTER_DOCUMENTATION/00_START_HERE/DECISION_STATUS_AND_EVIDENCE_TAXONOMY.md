# Decision Status and Evidence Taxonomy

**Status:** Normative documentation rule. **Purpose:** Keep design agreement, proposals, implementation and verification distinct.

## Status values
- **Approved:** The user accepted the design/decision. This does not authorize implementation.
- **Proposed:** A concept or option is under exploration; not a committed requirement.
- **Benchmark Required:** Candidate selection is blocked pending reproducible evaluation and hard-gate review.
- **Pending Decision:** A user decision is required before the design can be locked.
- **Deferred:** Intentionally postponed; do not implement unless reprioritized and approved.
- **Implementation Authorized:** The user explicitly approved a specific work package, scope, target, permissions and budget.
- **Implementation Verified:** Code/configuration exists and required tests/evidence passed; this status does not imply deployment or production acceptance unless explicitly stated.
- **Accepted/Released:** The user explicitly accepted the verified deliverable for the stated environment and release scope.
- **Blocked:** A prerequisite, safety gate or unresolved issue prevents progress.
- **Rejected:** The user or authorized review rejected the proposal.
- **Superseded:** A later decision replaces this item; retain history and link the replacement.

## Required metadata
Every decision/specification should state status, decision owner, source/provenance, date/version, scope, approval reference if any, implementation status, verification evidence and supersession relationship.

## Rules
1. Never use “Approved” as shorthand for “Implemented”.
2. Never use “Implementation Verified” without commit/build identity and test evidence.
3. A passing test suite is not user acceptance or deployment authorization.
4. “Proposed” and “Benchmark Required” items must not appear in active implementation scope without a later decision.
5. A later explicit user decision may supersede historical content; record the transition.
6. If status is ambiguous, mark Pending Decision and ask rather than infer.
