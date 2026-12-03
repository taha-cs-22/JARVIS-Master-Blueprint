# Work Package & Approval Standard

**Document ID:** JARVIS-GOV-004\
**Version:** 1.0\
**Status:** Proposed governance standard\
**Date:** 2026-12-02

## 1. Purpose

Define how an idea becomes an approved, bounded, auditable unit of work.

## 2. Lifecycle

Observe → Discover → Challenge → Simulate → Propose → User Approval →
Prepare → Execute → Verify → Evaluate → Learn.

The transition from Propose to User Approval is mandatory. Agent
agreement, confidence, urgency, or a successful simulation cannot bypass
it.

## 3. Work package schema

Every work package must contain:
- `work_package_id`
- `title`
- `objective`
- `requirements_baseline_id`
- `plan_version`
- `scope_in`
- `scope_out`
- `dependencies`
- `owner_agent_or_human`
- `permitted_tools`
- `permitted_paths`
- `data_classification`
- `risk_level`
- `resource_budget`
- `external_effects`
- `approval_record_id`
- `acceptance_criteria`
- `verification_plan`
- `rollback_plan`
- `status`
- `created_at` and `updated_at`

## 4. Approval record

The approval record binds consent to an exact plan and scope. A generic
approval such as "go ahead" must be resolved to a clearly displayed work
package and its boundaries before execution.

Required fields:
- Approval ID and status.
- User/approver identity.
- Exact requirements baseline and plan version.
- Hash or immutable reference to the approved content.
- Scope and exclusions.
- Work packages authorized.
- Acceptance criteria.
- Tool and data boundaries.
- Resource/cost ceilings.
- Approval timestamp and expiry/review condition.
- Revocation and supersession history.

## 5. Re-approval triggers

Renewed approval is required for:
- material scope change;
- new external side effects;
- new sensitive data access;
- expanded filesystem or process privileges;
- increased resource/cost budget beyond approved limits;
- changed deployment or startup behavior;
- irreversible or difficult-to-reverse action;
- change in acceptance criteria that weakens the agreed outcome.

Routine implementation details within the approved scope may proceed
without repeated prompts, provided no trigger above occurs.

## 6. Agent consensus

Agent reviews can identify defects, compare options, and recommend a
plan. Consensus is evidence, not authorization. Planner/builder systems
must stop at the approval boundary until a valid approval record exists.

## 7. Execution controls

Before each consequential tool call:
1. Resolve the requesting principal and work package.
2. Check approval status and scope binding.
3. Check tool permission and path/data boundaries.
4. Evaluate risk and external effects.
5. Emit an audit decision.
6. Execute only if all checks pass.
7. Record outcome and evidence.

## 8. Completion

A work package is complete only when acceptance criteria pass and
evidence is attached. Failed or partial work must be reported honestly.
Completion does not automatically authorize dependent packages.
