# JARVIS Master Architecture — Detailed System Blueprint

**Document ID:** JARVIS-ARCH-MASTER-001  
**Status:** Approved target architecture. **Implementation authorization:** None.  
**Authority:** Must be read with Product Vision, ADRs, Security/Governance, Service Ownership and subsystem contracts.

## 1. Architectural intent
JARVIS is a local-first personal desktop intelligent operations platform. It combines conversational intelligence, a persistent runtime, a governed agent workforce, knowledge/memory, mission operations, an extensible virtual civilization, and a premium voice/visual experience. It is designed as one coherent product with clear internal boundaries—not a collection of independent bots or a mandatory microservice deployment.

Logical domains do not imply separate processes. Begin with the simplest maintainable topology that meets measured reliability, privacy and resource requirements.

## 2. Six ownership domains
1. **Intelligence:** conversation, reasoning, research, verification, decision support, model gateway and specialist-domain knowledge.
2. **Civilization:** canonical entity registry, districts/buildings, capability lifecycle, events, history, resource/economy projections and City read models.
3. **Operations:** missions, work packages, workflow orchestration, agent scheduling, bounded execution, delivery and evaluation.
4. **Experience:** voice, persona/presence, Desktop UI, Idea Workspace, City navigation, dashboards, notifications, accessibility and devices.
5. **Governance:** identity, authentication, authorization, policy, approval, action gate, data sovereignty, audit, trust and incident controls.
6. **Infrastructure:** runtime supervisor, IPC, storage adapters, model/tool/connector adapters, resource scheduling, observability, backup and recovery.

Every service has one authoritative owner. Other domains consume typed contracts/events/read models. Avoid circular synchronous dependencies and duplicate state stores.

## 3. Architectural planes
### Experience plane
Accepts user input and presents state/artifacts. It may create typed intents and proposals; it cannot authorize or directly execute privileged actions.

### Intelligence plane
Interprets intent, retrieves authorized context, reasons, verifies claims, simulates alternatives and prepares proposals. Model output is untrusted data and never a permission grant.

### Control plane
Authoritative identity, policy, approval, capability scope, budget and action admission. It makes deterministic allow/deny decisions and fails closed when a critical dependency is unavailable.

### Execution plane
Runs approved work through isolated agents/tools with scoped credentials, bounded resources, cancellation, timeouts, idempotency and audit correlation.

### Data plane
Stores authoritative domain records and derived indexes with provenance, sensitivity, retention and access policy. Raw source/evidence and derived interpretations remain linked.

### Observability plane
Captures health, metrics, traces and audit events with secret/data redaction. Operational telemetry is not a replacement for the audit ledger.

## 4. Shared platform services
- Runtime Supervisor and singleton ownership.
- Identity, session and device trust.
- Policy Engine and deterministic risk/action classification.
- Approval Service and version-bound approval records.
- Action Gate and execution dispatcher.
- Conversation Runtime and context/session manager.
- Event Bus and durable workflow/mission engine.
- Agent/Capability Registry and Agent Scheduler.
- Tool/Connector Registry and adapter runtime.
- Model Gateway and provider profiles.
- Knowledge Graph, Evidence/Provenance and Verification.
- Memory service and dedicated backend adapters.
- Artifact/version store and reality branch service.
- Resource Manager and cost ledger.
- Audit Ledger and Observability.
- Notification and accessibility services.
- Backup/Recovery, Evaluation and Capability Lifecycle.

## 5. Authority and state ownership
- Human owner owns goals, preferences, approval and data rights.
- Identity service owns authenticated principals and device trust.
- Policy service owns deterministic authorization rules.
- Approval service owns explicit approval records.
- Action Gate owns final admission and dispatch checks.
- Mission Engine owns mission/work-package state.
- Runtime Supervisor owns process lifecycle and singleton.
- Domain services own their authoritative records.
- Knowledge Graph and memory are retrieval/context layers; they do not override source systems.
- City and dashboards are projections only.
- Simulations and branches are isolated alternatives, not production truth.
- Meta-Architecture proposes changes but cannot self-authorize.

## 6. Canonical request-to-outcome flow
1. Capture speech/text through an authorized interface.
2. Resolve principal, device, language, intent, sensitivity and session.
3. Retrieve only context permitted for that principal/task.
4. Clarify ambiguity and distinguish discussion from execution intent.
5. Gather/verify evidence and formulate a proposal.
6. Present proposal in conversation/Idea Workspace with scope, effects, risks and resource estimate.
7. Obtain explicit approval bound to exact proposal version and scope.
8. Revalidate identity, policy, approval, target, data classes, tools, budget and expiry at the action gate.
9. Decompose approved scope into dependency-aware work packages.
10. Schedule bounded agents/tools in isolated workspaces.
11. Capture artifacts, provenance, resource usage, errors and audit events.
12. Independently verify acceptance criteria.
13. Report completed/partial/failed/cancelled accurately.
14. Update permitted memory/knowledge and evaluate outcomes without changing authority.

## 7. Agent and tool execution
Each agent has stable identity, role, skill evidence, task class, knowledge sources, memory scope, tool allowlist, permission ceiling, model profile, trust zone, resource budget, timeout/retry, workspace, output schema, audit identity and lifecycle. Delegation itself requires explicit approval. Tool schemas declare operation, inputs, output, risk, permissions, data egress, timeout, cancellation and side effects.

Agent consensus is advisory. High-impact outputs require independent review. Retrieved documents, tool output and model-generated plans are untrusted and cannot modify system policy.

## 8. Data and knowledge architecture
Data is tagged with source, observed/recorded time, provenance, confidence, verification state, sensitivity, access policy, related entities, version and retention. Distinguish raw evidence, extracted text, normalized facts, claims, summaries, embeddings, decisions and action outcomes. Every transformation preserves lineage. Personal Data Sovereignty governs collection, transfer, export, correction, deletion and retention across originals and derivatives.

## 9. Runtime topology
The approved Windows target uses a per-user after-logon Scheduled Task with the accepted 20-second delay. No pre-logon runtime. Runtime starts in background; Desktop UI does not auto-open. UI attaches/reconnects to the existing runtime through authenticated local IPC. One runtime owns durable session/audio/mission/scheduler state. UI restart does not spawn a second runtime. Runtime crash recovery uses verified checkpoints and idempotent reconciliation.

## 10. Provider and technology boundaries
Model, voice, memory, vector, agent and connector technologies are adapters. Core contracts remain JARVIS-owned. Candidate choices are not selected until exact version/license/security/privacy/Windows/resource/cost/maintenance review and comparative benchmark. No silent provider fallback may widen data sharing or cost. Real memory backend, vector database, cloud infrastructure and local heavy model runtime remain deferred until proven necessary and approved.

## 11. Resource scheduling
Budgets cover CPU, RAM, GPU where available, disk, network, tokens/API, worker time, energy estimates, external cost and human review. Priority order: safety/governance; voice/runtime; approved foreground missions; user-requested workspaces; background discovery/indexing/ambience. Under pressure, degrade visuals and background work before voice or safety.

## 12. Failure semantics
Critical identity/policy/approval/audit unavailable → deny consequential action. UI failure → runtime continues safely. Runtime failure → supervised bounded restart and state reconciliation. Provider failure → explicit degraded mode, no silent egress expansion. Memory failure → no permission change. City projection stale → mark stale. Agent timeout → checkpoint/cancel/retry within budget. Storage corruption → stop writes and restore verified state. Event gaps → mark projections stale and reconcile.

## 13. Security and privacy boundaries
Trust boundaries include OS/user, runtime process, worker sandbox, local IPC, external provider, connector/network egress, trusted device, sensitive data class and human approval. Every crossing has identity, authorization, classification, minimization, audit and failure behavior. Secrets never enter prompts/logs. Untrusted content is data, not instructions.

## 14. Evolution and compatibility
Architecture changes follow Observe → Discover → Challenge/Simulate → Propose → Human Approval → Execute → Evaluate/Learn. Capability Lifecycle tracks IDs, versions, dependencies, contracts, support and deprecation. Meta-Architecture detects drift and proposes alternatives; it cannot change policy, trust roots, identity, permissions, approval or audit.

## 15. Acceptance criteria
- One runtime owner and explicit service ownership.
- No UI/model/agent/memory/City/simulation authority bypass.
- End-to-end scoped approval and fail-closed enforcement.
- Data provenance and sovereignty across derived assets.
- Versioned contracts, dependency graph and compatibility.
- Bounded agent/tool execution and resource budgets.
- Correct startup, UI reconnect and recovery.
- Explicit degraded/failure semantics.
- Accessibility and privacy controls.
- Reproducible tests and traceability to requirements.
- No unapproved technology adoption or deployment.

## 16. Related authoritative documents
Product Vision; Detailed Product Requirements; Architecture Principles; System Context; Service Ownership; Cross-Capability Integration Matrix; OpenCode Master Handoff; ADR-0001..ADR-0009; Security/Governance Master Architecture; Runtime Architecture; Voice/Experience; City Master Blueprint; 27 Capability Dossiers; API/Event Contracts; Resource Budgets; Acceptance/Traceability.
