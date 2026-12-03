# Non-Functional Requirements Specification — Detailed

**Document ID:** JARVIS-DOC-REQ-002. **State:** Reconstructed and expanded from historical Batch 01. **Implementation authorization:** None.

## Performance
- NFR-PERF-001 Voice, navigation, mission inspection, and local interactions must feel responsive; numeric targets require measurement on named hardware.
- NFR-PERF-002 Renderer cannot monopolize resources required by voice, governance, missions, or recovery.
- NFR-PERF-003 Progressive city detail; district view must not load every interior/asset.
- NFR-PERF-004 Background discovery/indexing/simulation use schedules, concurrency limits, cancellation, and budgets.

## Resource efficiency
- NFR-RES-001 Target profile: Ryzen 5 PRO 3500U class, about 14 GB RAM, integrated AMD Vega, constrained storage; re-measure before implementation.
- NFR-RES-002 Declare measured idle/typical/peak CPU/RAM per subsystem; do not invent budgets.
- NFR-RES-003 Configurable data/cache locations and retention/cleanup for models, indexes, logs, temp files, assets.
- NFR-RES-004 Under pressure reduce resolution, LOD, animation, particles, loaded regions before core runtime.
- NFR-RES-005 Resource guard suspends nonessential work at validated CPU/RAM/disk/thermal thresholds.

## Reliability
- NFR-REL-001 UI crash/close does not terminate healthy permitted runtime.
- NFR-REL-002 Startup/shutdown/restart/upgrade deterministic and observable.
- NFR-REL-003 Optional provider/connector/visual/agent failure isolated from unrelated core.
- NFR-REL-004 Recovery preserves integrity, prevents duplicate side effects, reports uncertainty.
- NFR-REL-005 Material failures, dropped events, incomplete deliveries, partial recovery are visible/auditable.

## Security
- NFR-SEC-001 Least privilege for every process/agent/tool/integration.
- NFR-SEC-002 Deny by default for unknown/unconfigured actions.
- NFR-SEC-003 Isolation boundaries appropriate to project/agent/tool/connector risk.
- NFR-SEC-004 Secrets stored securely and exposed only to required component; excluded from logs/prompts.
- NFR-SEC-005 Dependencies/tools inventoried, versioned, reviewed; install/upgrade separately authorized.
- NFR-SEC-006 Material security/authorization events attributable and tamper-evident.

## Privacy and data governance
- NFR-PRIV-001 Classify data before external provider transfer.
- NFR-PRIV-002 External model/API use follows provider policy, data scope, user-approved settings.
- NFR-PRIV-003 Wake-word processing local; audio beyond wake detection explicitly described by pipeline/provider.
- NFR-PRIV-004 Logs/audio/transcripts/artifacts/memory/caches have retention/deletion; audit retention distinct from user memory.
- NFR-PRIV-005 Retrieval enforces caller access; semantic similarity never bypasses authorization.

## Usability and accessibility
- NFR-UX-001 Voice-first without making desktop operations inaccessible.
- NFR-UX-002 Workspace changes preserve relevant task/dialogue context.
- NFR-UX-003 States use more than color alone.
- NFR-UX-004 Errors explain failure, safe state, affected data, and next action.
- NFR-UX-005 User can inspect work, pause/cancel supported operations, review approvals, understand running state.

## Maintainability and interoperability
- NFR-MAINT-001 Contract-first boundaries.
- NFR-MAINT-002 Replaceable technology adapters where practical.
- NFR-MAINT-003 Avoid unnecessary distributed complexity; modular monolith is a starting recommendation subject to code review.
- NFR-MAINT-004 Interface/requirement/data/permission/lifecycle changes update docs/tests.
- NFR-MAINT-005 Reproducible build/test/migration/recovery.
- NFR-INT-001 Provider/connectors through gateways.
- NFR-INT-002 Persisted data/events versioned with compatibility/migration.
- NFR-INT-003 User-owned data/artifacts exportable in open formats where practical.

## Observability and testability
- NFR-OBS-001 Correlation across request/mission/task/agent/tool/artifact/event.
- NFR-OBS-002 Critical components expose health/readiness.
- NFR-OBS-003 Resource telemetry attributable to components and where feasible missions/providers.
- NFR-OBS-004 Dashboards distinguish live/delayed/cached/unavailable/estimated/unknown.
- NFR-TEST-001 Core logic testable without live providers.
- NFR-TEST-002 Deterministic mocks for services/models/storage/events.
- NFR-TEST-003 Failure injection for timeout/crash/partial write/network loss/duplicate events/interruption.
- NFR-TEST-004 Security regression for authorization/approval/isolation/secrets.

## Quantitative targets requiring measurement
Wake false accept/reject; Egyptian Arabic STT accuracy/latency; TTS latency/quality; interruption latency; response latency; orchestration overhead; subsystem idle/peak RAM/CPU; 3D frame time/memory by LOD; RTO/RPO; backup verification; storage growth/retention. Each benchmark records hardware, versions, workload, sample size, method, results, limitations, and decision. No arbitrary numeric targets are declared.
