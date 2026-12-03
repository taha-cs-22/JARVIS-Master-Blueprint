# Infrastructure and Runtime Readiness Gates

**Status:** Planning only. **Implementation authorization:** None. No gate passes from documentation alone.

## Gate A — Host readiness
Verify OS/build, user account, privilege level, disk headroom, memory/CPU, graphics capability, microphone/device permissions, startup mechanism, backup and restore. Review current security state. An unresolved host incident blocks host-mutating work and Sandbox reboot. Record exact evidence and environment.

## Gate B — Runtime foundation
Verify singleton process ownership, protected IPC, identity, policy, approval, audit, storage, resource guard, health/readiness, graceful shutdown, crash recovery and event replay. Restricted actions fail closed when control-plane dependencies are unavailable.

## Gate C — Voice readiness
Verify local wake path, VAD, STT/TTS adapters, Egyptian Arabic benchmark, interruption/barge-in, microphone privacy, false wake behavior, device switching and offline/error handling. Wake detection is not authentication.

## Gate D — Data readiness
Verify schema versioning, migrations, backup, restore, retention, data sovereignty, provenance, memory access filtering, derived-index lifecycle, encryption and deletion semantics.

## Gate E — Worker readiness
Verify process isolation, tool broker, permission ceilings, resource budgets, cancellation, audit, output validation, deterministic mocks, egress controls and cleanup.

## Gate F — Desktop/visual readiness
Verify runtime attach/reconnect, no auto-open UI, locked visibility modes, adaptive presentation invariants, accessibility, low-resource rendering, truthful City projections, Idea Workspace approval boundaries.

## Gate G — External/hybrid readiness
Review provider/connector threat model, data egress, data residency, terms, cost caps, revocation, failure isolation, secrets and explicit user approval. No provider fallback may widen data exposure.

## Gate H — Release/recovery readiness
Verify backup restore, update rollback, migration rollback, observability, incident response, support diagnostics, privacy-safe logs, accessibility, performance and full acceptance. Human release approval required.

## Gate evidence
Each gate records owner, requirements, exact environment, commands, results, test IDs, evidence hashes, failures/skips, residual risk, rollback and human acceptance. A partial result is not a pass.
