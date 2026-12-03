# City Directors, Agent Population and Governance

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

## 1. District director role
A district director is a coordination/representation role responsible for reporting district health, aligning registered capabilities, proposing staffing, identifying dependency gaps, and surfacing blockers. It is not an independent sovereign or policy authority.

## 2. Director descriptor
Director ID; district ID; principal/agent identity; responsibilities; capability links; read scopes; tool scope; memory scope; resource budget; escalation route; lifecycle; audit principal. A director cannot grant permissions, alter policy, approve work, create unregistered agents or spend resources.

## 3. Agent population model
Each represented agent maps to an Agent Registry entry with identity, role, skills, current approved assignment, availability, model profile, resource budget, memory scope, permissions, health, performance evidence and audit principal. Presence/activity animations derive from runtime events.

## 4. Workforce lifecycle
Proposed → Reviewed → Registered → Available → Assigned → Running → Paused/Blocked/Awaiting Approval → Verifying → Completed/Unavailable → Retired. Registry and runtime remain authoritative. City population counts are derived, never decorative estimates.

## 5. Governance
Workforce changes follow explicit user approval where consequential. Agents receive least privilege and scoped memory. Human owner remains accountable for high-impact decisions. Agent-to-agent delegation must remain inside the parent work package's scope and budget.

## 6. Social/collaboration model
Agents may share task status, artifacts and permitted knowledge through typed events. They cannot exchange credentials, approvals, unrestricted memory or hidden side-channel instructions. Conflicting outputs are preserved for independent review.

## 7. Acceptance
No ghost agents; exact mapping to registry; director authority limited to coordination; accurate assignment and availability; bounded delegation; audit of staffing changes; revoked agents disappear from active projections without erasing history.
