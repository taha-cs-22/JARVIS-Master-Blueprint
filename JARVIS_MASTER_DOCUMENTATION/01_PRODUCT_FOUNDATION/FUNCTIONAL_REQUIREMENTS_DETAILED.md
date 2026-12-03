# Functional Requirements Specification — Detailed

**Document ID:** JARVIS-DOC-REQ-001. **State:** Reconstructed and expanded from historical Batch 01 and approved follow-up decisions. **Implementation authorization:** None.

A requirement is complete only with implementation reference, reproducible test, evidence, permission verification where relevant, and documented limitations.

## Assistant and dialogue
- FR-ASSIST-001 Primary identity; FR-ASSIST-002 persona/voice/visual/memory/permission separation; FR-ASSIST-003 scoped dialogue context; FR-ASSIST-004 contextual reference resolution with clarification; FR-ASSIST-005 distinguish ask/research/analyze/propose/prepare/execute/inspect/cancel/approve; FR-ASSIST-006 interruption and barge-in without corrupting mission state.

## Voice
- FR-VOICE-001 local wake with readiness/listening/detection/error/shutdown states; FR-VOICE-002 VAD and silence boundaries; FR-VOICE-003 STT returns text/confidence/locale/timing/provider metadata; FR-VOICE-004 TTS uses active voice and exposes completion/interruption/failure; FR-VOICE-005 fallback only to configured/permitted capabilities, never pretend offline capability exists.

## Visual modes
- FR-UI-001 Immersive large central purple Core; FR-UI-002 Compact floating Core; FR-UI-003 Hidden UI with only authorized background runtime; FR-UI-004 consistent idle/listening/thinking/speaking/interrupted/unavailable/error semantics; FR-UI-005 no transcript-first primary conversation surface.

## Runtime and desktop
- FR-RUNTIME-001 runtime/UI lifecycle separation; FR-RUNTIME-002 after-logon background startup without auto-open UI; FR-RUNTIME-003 UI close does not stop permitted runtime work and explicit shutdown explains scope.
- FR-DESKTOP-001 Assistant/Civilization/Projects/Dashboards/System-Governance workspaces; FR-DESKTOP-002 preserve context; FR-DESKTOP-003 deep-link authorized unique entities; FR-DESKTOP-004 compose related views with source/freshness.

## Missions and workflows
- FR-MISSION-001 measurable goal, scope, exclusions, constraints, acceptance, risk, capabilities, dependencies, resources, approvals, execution/verification/delivery; FR-MISSION-002 readiness validation; FR-MISSION-003 explicit state transitions with actor/reason/time/event; FR-MISSION-004 pause/cancel/block/resume with honest irreversible-action reporting; FR-MISSION-005 completion requires verification or documented human exception.
- FR-WORKFLOW-001 versioned reusable workflows; FR-WORKFLOW-002 explicit dependencies and safe parallel branches; FR-WORKFLOW-003 bounded idempotency-aware retries.

## Agents, skills, tools
- FR-AGENT-001 stable identity/role/capabilities/skills/model/memory/tools/permissions/budget/isolation/lifecycle/audit; FR-AGENT-002 enforce assigned scope per invocation; FR-AGENT-003 correlate agent/tool/handoff/decision events; FR-AGENT-004 preserve and arbitrate/escalate disagreement.
- FR-SKILL-001 versioned skill contracts. FR-TOOL-001 registered tool schema/scope/side-effect/risk/timeout/retry/credential-reference/audit. FR-TOOL-002 gate external/destructive side effects.

## Memory and knowledge
- FR-MEM-001 separate working, episodic, semantic, procedural, project, operational/audit records; FR-MEM-002 Hindsight advisory only.
- FR-KNOW-001 preserve source/time/provenance/confidence/verification/sensitivity/access/version/relationships; FR-KNOW-002 expose stale/unknown/unavailable/unverified states.

## Civilization OS and visual
- FR-CIV-001 stable spatial IDs for worlds/districts/neighborhoods/buildings/floors/facilities; FR-CIV-002 map spatial entities to runtime entities without moving ownership; FR-CIV-003 explicit lifecycle; FR-CIV-004 real events source/time and decorative separation; FR-CIV-005 governed expansion; FR-CIV-006 persist logical world state while loading assets on demand.
- FR-VIS-001 resolve authorized entity/view; FR-VIS-002 compose views; FR-VIS-003 preserve authoritative data reference/freshness; FR-VIS-004 on-demand regions, LOD, culling, adaptive quality.

## Governance and audit
- FR-GOV-001 evaluate actor/target/operation/environment/context/risk/resource; FR-GOV-002 exact scoped approval; FR-GOV-003 material scope changes invalidate/revalidate; FR-GOV-004 audit actor/action/target/decision/policy/approval/time/correlation/outcome; FR-GOV-005 no agent/model/memory/workflow/visual/integration may change core policy or self-grant permissions.

## Resources and reliability
- FR-RES-001 attribute resource use by component and where feasible mission/agent/model/workspace; FR-RES-002 core runtime/safety/authorized work outrank visuals/background.
- FR-REL-001 checkpoint long-running work; FR-REL-002 idempotency for side effects; FR-REL-003 graceful degradation; FR-REL-004 verify restored data and mission state.

## External integration
- FR-EXT-001 registered gateway access; FR-EXT-002 least-privilege scopes; FR-EXT-003 secrets excluded from prompts/source/plain logs/docs; FR-EXT-004 disconnect/revoke and record capability impact.

## Additional approved capability requirements
FR-DATA-001 data sovereignty and inspect/export/correct/delete; FR-EVID-001 evidence lineage; FR-TIME-001 temporal dimensions; FR-BRANCH-001 isolated reality branches; FR-RISK-001 cascade analysis without automatic action; FR-GROWTH-001 evidence-backed user-directed mastery; FR-CONTEXT-001 trusted minimal context handoff without authority transfer; FR-CAP-001 lifecycle/version/migration/rollback; FR-A11Y-001 equivalent access to essential tasks through accessible voice, keyboard, text, assistive-input, and structured non-spatial alternatives, with accessible approvals and safety controls; FR-META-001 architecture analysis/proposals without self-approval or policy mutation.
