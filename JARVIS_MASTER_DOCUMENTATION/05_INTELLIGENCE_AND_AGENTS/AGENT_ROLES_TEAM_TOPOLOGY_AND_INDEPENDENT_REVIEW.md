# Agent Roles, Team Topology and Independent Review

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

## Team topology
A mission orchestrator coordinates specialist agents through work packages. A project lead agent may coordinate dependencies but has no authority beyond its own scope. Specialist agents return typed artifacts. An independent validator reviews critical outputs using a separate context.

## Core roles
Conversation Planner; Researcher; Domain Specialist; Architect; Implementer; Tester; Security Reviewer; Evidence Curator; Independent Validator; Documentation Steward; Operations Analyst. Roles are templates, not permission grants.

## Separation of duties
The author cannot be the sole validator of high-impact work. Requester cannot approve its own action. Agents cannot change their permission ceiling or select a broader tool. Approval is external to the agent team.

## Delegation
Delegation is explicit and visible. Parent work package defines target scope, allowed actions, data, budget, timeout, output contract, and stop conditions. Child tasks cannot exceed parent scope. Re-delegation requires explicit permission and remains within the original ceiling.

## Review
Validator receives a fresh evidence bundle, reproduction steps, acceptance criteria, and relevant context, but not the author's private reasoning state. It attempts negative controls and records disagreement. Human review is required where risk or ambiguity warrants.

## Acceptance
No hidden subagents, no scope escalation, independent review evidence, budget enforcement, and complete parent/child task audit.
