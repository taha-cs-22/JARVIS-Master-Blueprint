# Agent, Mission & Workflow Contracts

**Document ID:** JVC-TA-008  
**Status:** Design specification

## 1. Purpose

Specify how JARVIS turns user intent into governed work across agents, skills, workflows and missions. These are distinct concepts and must not be conflated.

## 2. Core distinctions

- **Agent:** an identified worker role with a model profile, skills and scoped permissions.
- **Skill:** a reusable capability with a defined input/output contract.
- **Workflow:** an ordered or conditional process connecting activities.
- **Mission:** the user-facing goal, scope, constraints, success criteria and delivery obligation.
- **Task:** a bounded unit of work within a mission.
- **Execution Attempt:** one concrete try at performing a task.

## 3. Mission contract

A Mission must define:
- requester and intent;
- goal and measurable success criteria;
- scope and exclusions;
- constraints and assumptions;
- data classification;
- required capabilities;
- task dependency graph;
- proposed agent assignments;
- resource and time budgets;
- approval gates;
- verification plan;
- delivery format;
- cancellation and rollback expectations.

A mission cannot enter execution merely because a plan exists. Required approvals must be bound to the exact scope and action.

## 4. Agent contract

Agent profile:
- stable agent ID and version;
- role and domain;
- supported skills;
- model capability profile;
- permitted data classes;
- tool capabilities;
- memory access scope;
- resource budget;
- concurrency limit;
- timeout and retry policy;
- quality and security evaluation profile.

An agent receives only task-relevant context. It must declare uncertainty and must not claim to have executed a tool unless a tool invocation record confirms it.

## 5. Skill contract

Each skill specifies:
- ID, version and description;
- purpose and non-goals;
- input schema and validation;
- output schema;
- preconditions and postconditions;
- required capabilities and approvals;
- dependencies;
- timeout and resource budget;
- side-effect classification;
- error taxonomy;
- test fixtures and acceptance criteria;
- provenance requirements.

Skills should be deterministic where possible and isolate model reasoning from side-effecting adapters.

## 6. Workflow contract

A workflow is versioned and contains nodes, transitions, conditions, retries, compensation actions, deadlines and human handoff points. Workflow runs persist checkpoints. Editing a workflow definition does not retroactively alter a running instance unless a controlled migration is approved.

## 7. Multi-agent orchestration

A typical governed sequence:
1. JARVIS clarifies intent and creates mission proposal.
2. Planner decomposes goal and dependencies.
3. Research/analysis agents collect evidence.
4. Specialist agents create candidate outputs.
5. Security/policy review checks boundaries.
6. Independent QA verifies deliverables against criteria.
7. JARVIS presents findings, gaps and approval requests.
8. Approved execution occurs through Tool Broker.
9. Delivery service packages verified outputs.
10. Evaluation records outcome and candidate lessons.

The orchestrator coordinates; it does not grant permissions.

## 8. Conflict and disagreement

Agents may disagree. Preserve distinct claims, evidence and confidence. An arbitration step compares support, assumptions and tests. Do not average incompatible conclusions or manufacture consensus. Escalate material unresolved conflicts to the user.

## 9. Handoff and delivery

Every handoff contains sender, recipient, mission/task, artifact references, version/hash, evidence, verification status, known limitations, required next action and receipt state. A delivery is not complete until the receiver acknowledges or the delivery policy records a terminal outcome.

## 10. Cancellation and compensation

Cancellation is cooperative and state-aware. Read-only tasks may stop immediately; external side effects may require compensation or reconciliation. Never represent cancellation as rollback unless rollback was verified. A task with unknown external outcome enters reconciliation.

## 11. Acceptance criteria

- Agent, Skill, Workflow, Task and Mission have separate identifiers and contracts.
- Agent permissions are scoped and checked at invocation.
- Every task has verifiable completion criteria.
- Disagreements and uncertainty are preserved.
- A mission cannot bypass approval gates through workflow composition.
