# Local Infrastructure Architecture
**Document ID:** JAR-INF-LOCAL-002

## 1. Purpose and scope
Define the single-device baseline for JARVIS while preserving the ability to distribute workloads later. The local baseline is designed for a constrained Windows laptop, not a workstation or gaming PC. It must remain useful when internet access is absent, while clearly identifying functions that require hosted services.

## 2. Hardware planning baseline
The currently known reference device is an HP EliteBook 745 G6 with AMD Ryzen 5 PRO 3500U (4 cores / 8 threads), approximately 13.9 GB RAM, AMD Vega integrated graphics, and no NVIDIA GPU. The latest detailed OS report identified Windows 10 Pro 22H2; the target OS MUST be revalidated at implementation time because older records differ. Disk capacity is constrained, and D: is preferred where practical because C: has been space-limited.

This is a planning profile, not a permanent product ceiling. JARVIS MUST support stronger future devices without requiring a redesign.

## 3. Local topology
- **LOC-COMP-01 Runtime Supervisor:** starts core services, tracks health, performs controlled restart.
- **LOC-COMP-02 Voice Front Door:** local wake-word path, audio device selection, session activation.
- **LOC-COMP-03 Policy Client:** obtains policy decisions; fails closed for protected operations.
- **LOC-COMP-04 Local Event Journal:** durable minimal event and mission metadata.
- **LOC-COMP-05 Resource Governor:** measures headroom and admits/throttles workloads.
- **LOC-COMP-06 Model Gateway Adapter:** abstracts local and hosted inference endpoints.
- **LOC-COMP-07 Worker Host:** starts constrained task workers.
- **LOC-COMP-08 Data Services:** database/index/cache adapters, each independently configurable.
- **LOC-COMP-09 Presentation Host:** desktop, Energy Core, and Civilization renderer.
- **LOC-COMP-10 Diagnostics & Recovery:** health summaries, backup coordination, crash reports.

The initial implementation may colocate components, but their logical contracts and restart boundaries MUST remain explicit.

## 4. Disk layout principles
The installer SHOULD allow the user to choose a data root. The default proposal is a user-selected location, with D: preferred when available and sufficiently healthy. Do not hardcode `D:\` as universally present. Separate:
- binaries and signed application files;
- mutable configuration;
- databases and memory;
- model files and speech assets;
- cache and temporary files;
- logs, audit records, and crash diagnostics;
- backups and export packages.

Each category MUST declare size limits, retention, cleanup safety, and whether it can be relocated. Audit records and durable mission state MUST NOT be treated as disposable cache.

## 5. Resource envelopes
The baseline must reserve headroom for Windows and user applications. The system MUST measure actual free memory and disk space instead of assuming nominal capacity. Suggested initial policy bands (to be validated by benchmark):
- interactive core: protected reservation;
- voice session: high priority, short-lived;
- policy/audit: high priority, bounded and durable;
- active mission workers: admitted by CPU/RAM budget;
- city renderer: adaptive, capped, and suspendable;
- background discovery: low priority and aggressively throttled;
- local model inference: optional, demand-started, and disabled when it threatens interactive responsiveness.

A conservative starting guard may pause optional workloads when free RAM approaches 1 GB or free D: space approaches 5 GB, reflecting previously used safety thresholds. These are provisional safety guardrails, not universal system requirements; implementation must make them configurable and verify the actual target volume.

## 6. Normative requirements
- **LOC-REQ-001 MUST:** core wake-word and policy paths MUST not depend on the 3D renderer.
- **LOC-REQ-002 MUST:** data root selection MUST be explicit and validated for write access, free space, and filesystem suitability.
- **LOC-REQ-003 MUST:** large model assets MUST be optional, separately managed, and removable without deleting user memory.
- **LOC-REQ-004 MUST:** cache cleanup MUST never delete audit, user-created data, or the only copy of mission state.
- **LOC-REQ-005 MUST:** background work MUST yield under interactive load.
- **LOC-REQ-006 SHOULD:** heavy local services SHOULD be demand-started.
- **LOC-REQ-007 SHOULD:** local services SHOULD expose independent health and restart boundaries.

## 7. Contracts and lifecycle
The local supervisor accepts a signed component manifest and configuration snapshot. It validates versions, dependencies, resource budget, and trust policy before starting a component. Each component returns readiness, degraded capabilities, and a heartbeat. Stop requests include a drain deadline and cancellation token.

Local data services use transactional writes where supported. Event journal append operations require monotonic sequence IDs and integrity checks. Cache interfaces MUST identify entries as reconstructible and carry expiry/eviction policy.

## 8. Failure modes
- Disk low: stop downloads/model acquisition, reduce cache, pause background indexing, retain protected records.
- RAM low: suspend optional renderer detail and background workers, then reject new nonessential tasks.
- CPU saturation: lower background concurrency; keep audio capture and policy responsiveness prioritized.
- Audio device change: re-enumerate and request a user choice if ambiguous; do not silently capture from an unexpected device.
- Database unavailable: enter restricted mode; do not pretend durable writes succeeded.
- OS restart: recover from journal/checkpoints; reconcile incomplete missions as `Interrupted`, not `Succeeded`.

## 9. Security and privacy
Local does not mean unrestricted. Use per-component identities, least privilege, protected secret storage, explicit file-system scopes, and user-visible device access indicators where appropriate. Local diagnostic export requires redaction and user authorization.

## 10. Observability
Track per-component CPU/RAM, startup duration, disk growth, cache eviction, audio endpoint changes, worker counts, throttling reason, and local database health. Resource pressure events must include the threshold and policy action.

## 11. Acceptance criteria
- **LOC-ACC-001:** core voice activation works when cloud and renderer are unavailable, subject to local wake-word implementation.
- **LOC-ACC-002:** relocating the data root preserves all user data and references.
- **LOC-ACC-003:** low-disk cleanup preserves protected records.
- **LOC-ACC-004:** background jobs demonstrably yield to interactive voice.
- **LOC-ACC-005:** restart recovery distinguishes interrupted work from completed work.
- **LOC-ACC-006:** baseline laptop profile remains responsive under defined representative workload.

## 12. Open decisions
Benchmark Windows service/process models, local database choices, audio stack, local inference feasibility, and disk placement. Do not assume the current laptop can host multiple large models or a high-fidelity continuously rendered city.
