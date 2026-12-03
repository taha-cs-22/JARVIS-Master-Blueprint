# City Directors, Agent Population and Governance

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

## Directors
A district director is a coordination role responsible for reporting health, aligning registered capabilities, proposing staffing, and surfacing blockers. A director cannot grant permissions, alter policy, approve work, or create an unregistered agent.

## Agent representation
Each represented agent maps to an Agent Registry entry with identity, role, skills, current assignment, availability, model profile, resource budget, memory scope, permissions, health, and audit principal. Presence and activity animations derive from runtime events.

## Workforce lifecycle
Proposed → Reviewed → Registered → Available → Assigned → Running → Paused/Blocked → Completed/Unavailable → Retired. Runtime state remains authoritative.

## Governance
Workforce changes follow explicit user approval where consequential. Agents receive least privilege and scoped memory. Human owner remains accountable for high-impact decisions.

## Acceptance
No ghost agents; exact mapping to registry; director authority limited to coordination; accurate assignment and availability; full audit of staffing changes.
