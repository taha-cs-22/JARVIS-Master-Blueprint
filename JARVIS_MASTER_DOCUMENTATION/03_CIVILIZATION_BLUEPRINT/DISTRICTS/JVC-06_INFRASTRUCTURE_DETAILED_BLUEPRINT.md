# JVC-06 — Infrastructure District: Detailed District Blueprint

**Status:** Approved design. **Implementation authorization:** None.  
**District director:** Infrastructure Director. **Purpose:** Provide reliable, resource-aware runtime foundations.

## Mission
Infrastructure District supplies compute, storage, networking, model/provider connectivity, background runtime, worker isolation, device integration and operational health. The design is local-first and Windows-first for the current target. It must fit constrained hardware and cannot silently expand into paid cloud services or heavyweight infrastructure.

## Neighborhoods
- **Runtime Core:** single runtime owner, service lifecycle, startup, shutdown, health and recovery.
- **Compute Exchange:** CPU/RAM scheduling, worker pools, concurrency ceilings and priority classes.
- **Model Gateway:** local/hosted provider adapters, routing, quotas, fallback policy and data-egress enforcement.
- **Storage Quarter:** relational/state storage, object/artifact storage, indexes, backups and retention.
- **Network & IPC District:** local IPC, authenticated channels, event delivery, TLS for external links and bounded retries.
- **Worker Isolation Park:** per-agent workspaces, sandbox profiles, process boundaries, tool allowlists and cleanup.
- **Windows Integration Hub:** per-user background startup, tray/desktop lifecycle, OS notifications, hotkeys and device discovery.
- **Observability Tower:** health, metrics, traces, logs, resource telemetry and freshness indicators.
- **Deployment & Recovery Depot:** installation, configuration, upgrade, rollback, backup verification and disaster recovery.

## Runtime invariants
The runtime starts automatically after user logon using the approved per-user Scheduled Task design, with the accepted 20-second delay. No pre-logon runtime is required. The Desktop UI does not auto-open and attaches/reconnects to the existing runtime. UI restart must not create a second audio, mission, scheduler or memory authority. The runtime must expose health and safe shutdown behavior.

## Resource hierarchy
Safety, identity, policy, audit and active voice interaction outrank approved foreground missions; foreground missions outrank background discovery, indexing and City ambience. Rendering and background workloads are throttled under memory/CPU pressure. Track measured versus estimated resource consumption and enforce budgets.

## Provider strategy
The Model Gateway is provider-neutral. Local-first is preferred where practical, while current low-cost/free hosted APIs may be evaluated as candidates. No provider, subscription, model download, external account, paid quota or cloud deployment is selected without explicit approval. Sensitive data must not be routed to a different provider as silent fallback.

## Dependencies and contracts
Depends on OS process/service manager, configuration/secret storage, policy, event bus, storage adapters, model gateway, agent orchestrator, resource scheduler, observability, backup/recovery and Desktop client. All adapters have versioned contracts and deterministic mock tests.

## Failure behavior
Runtime crash → supervised restart with bounded backoff and state recovery. UI disconnect → runtime continues within policy. Provider outage → local/degraded mode or explicit unavailable state. Storage corruption → stop writes and recover from verified backup. Resource ceiling → throttle or pause low-priority work. IPC identity failure → reject connection.

## Acceptance
Verify single runtime ownership; startup after logon/no UI auto-open; 20-second delay; attach/reconnect; no duplicate jobs; resource ceilings; provider egress controls; backup/restore; graceful degradation; and no unapproved service, dependency or cost.
