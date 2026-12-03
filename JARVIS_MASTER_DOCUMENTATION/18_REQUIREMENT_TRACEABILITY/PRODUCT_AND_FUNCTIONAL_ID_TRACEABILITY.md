# Product and Functional Requirement ID Traceability

**Status:** Design-level mapping; implementation and test evidence remain pending.

## Product requirement mapping
| Source ID | Current specification | Primary verification group |
|---|---|---|
| PRD-01 | Assistant Identity, Voice Runtime, ADR-0005 | Identity/persona/context/ambiguity tests |
| PRD-02 | Egyptian Arabic STT/TTS, Wake Pipeline | Dialect, wake, VAD, interruption benchmarks |
| PRD-03 | Energy Core and Visual Interaction, ADR-0003/0005 | Three visibility modes and presentation invariance |
| PRD-04 | Desktop Workspaces, Runtime Architecture | Workspace navigation, UI/runtime lifecycle |
| PRD-05 | City master, district/neighborhood/building blueprints | Registry mapping, persistence, resource-aware LOD |
| PRD-06 | Visual Engine and City Dashboard specs | Entity resolution, provenance, freshness |
| PRD-07 | Personal OS and Project Estates | Project identity, state consistency |
| PRD-08 | Mission and Work Package contracts | Readiness, lifecycle, dependency, verification |
| PRD-09 | Agent Workforce and Team Topology | Scope, disagreement, independent review |
| PRD-10 | Tool Registry and Skill Contracts | Tool schemas, permissions, side-effect gates |
| PRD-11 | Memory/Knowledge and Hindsight Adapter | Memory separation, access, provenance |
| PRD-12 | Continuous Evolution and Opportunity Discovery | Proposal evidence, explicit approval |
| PRD-13 | Governance, Policy, Approval, Audit | Scope, revocation, no self-authorization |
| PRD-14 | Local-first Model Strategy | Provider egress and offline degradation |
| PRD-15 | Resource Budget and Adaptive Execution | Budget/pressure/priority tests |
| PRD-16 | Recovery and Reliability | Checkpoint, retry, cancellation, restore |
| PRD-17 | External Relations and Connector Contracts | Scope, credential, disconnect tests |
| PRD-18–27 | Dedicated ten-capability specifications | Capability-specific tests in Master Acceptance Catalog |

## Functional requirement group mapping
| ID family | Requirement focus | Primary design | Test themes |
|---|---|---|---|
| FR-ASSIST | Identity, context, references, intent, interruption | Voice Runtime; Persona Governance | Context resolution, ambiguity, barge-in |
| FR-VOICE | Local wake, VAD, STT, TTS, fallback | Wake/Audio; STT/TTS Evaluation | Locality, confidence, failure/fallback |
| FR-UI | Immersive, Compact, Hidden, state semantics | Energy Core; ADR-0003 | Mode behavior, no transcript-first UI |
| FR-RUNTIME | Runtime/UI separation, startup, close | Runtime Architecture; ADR-0002 | Singleton, startup, UI close/reconnect |
| FR-DESKTOP | Workspaces, context, deep links, multi-view | Desktop Workspaces | Navigation, access, freshness |
| FR-MISSION | Mission definition/readiness/lifecycle/cancel/verify | Mission contracts | State transitions, partials, cancellation |
| FR-WORKFLOW | Version, dependencies, retry | Agent Orchestration | Immutable running version, idempotency |
| FR-AGENT | Registration, scope, event history, disagreement | Workforce/Team Topology | Permission ceiling, conflict handling |
| FR-SKILL / FR-TOOL | Contracts and side-effect gate | Tool Registry | Schema, policy, audit |
| FR-MEM / FR-KNOW | Memory categories, advisory Hindsight, provenance/freshness | Memory/Knowledge contracts | Scope, stale, lineage |
| FR-CIV | Spatial registry, runtime mapping, lifecycle, events, expansion, persistence | Civilization OS and City | Stable IDs, event replay, lifecycle |
| FR-VIS | Entity resolution, composition, data identity, rendering | Visual Engine | Deep links, source identity, LOD |
| FR-GOV | Policy, scoped approval, revalidation, audit, protected authority | Governance/Action Gate | Deny, expiry, mismatch, tamper |
| FR-RES / FR-REL | Resource accounting, priority, checkpoints, idempotency, recovery | Resource/Recovery | Pressure, checkpoint, restore |
| FR-EXT | Gateway, least privilege, secrets, disconnect | External Relations | Scope, redaction, revocation |
| FR-DATA / EVID / TIME | Sovereignty, provenance, temporal facts | Data Architecture | Export/delete, source, time zones |
| FR-BRANCH / RISK | Branch isolation and cascade analysis | Simulation | No production mutation, scenario replay |
| FR-GROWTH / CONTEXT | Mastery and device continuity | Personal Growth/Device Contracts | Evidence, device trust, authority isolation |
| FR-CAP / A11Y / META | Lifecycle, accessibility, architecture proposals | Governance/Accessibility | Compatibility, assistive tests, no self-approval |

## Acceptance evidence fields
For each ID, later implementation tracking must record: code reference, commit, test IDs, test run, environment, artifact/evidence pointer, pass/fail/skip, limitation, reviewer, and explicit acceptance status. A design mapping is not proof of implementation.
