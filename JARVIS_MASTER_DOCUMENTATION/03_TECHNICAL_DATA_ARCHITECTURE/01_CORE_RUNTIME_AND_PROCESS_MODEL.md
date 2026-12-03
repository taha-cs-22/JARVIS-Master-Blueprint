# Core Runtime & Process Model

**Document ID:** JVC-TA-001  
**Status:** Design specification

## 1. Purpose and boundaries

Define how JARVIS starts, supervises, communicates between and shuts down its runtime processes. The runtime is the operational host for permitted work; the desktop is a client of that runtime, not its parent authority.

## 2. Process topology

### 2.1 Logical processes

- **JARVIS Supervisor:** startup coordination, process health, restart policy and shutdown orchestration.
- **Core Runtime:** session management, intent routing, mission state coordination and service composition.
- **Governance Runtime:** identity, policy, approvals and audit interfaces. It may initially share a process with Core Runtime but must retain a separate logical boundary.
- **Worker Host:** executes approved jobs in isolated worker contexts; workers are short-lived where practical.
- **Voice Host:** local wake-word/audio capture pipeline, independent of the desktop window.
- **Desktop Client:** presentation, navigation and user interaction.
- **Renderer Host:** optional 3D/visualization process, restartable without stopping missions.
- **Integration Host:** adapters for external APIs and OS-facing tools, constrained by capability policy.

A minimal deployment may consolidate hosts. Consolidation must not erase principal identity, API contracts, resource limits or failure isolation.

## 3. Startup sequence

1. Supervisor starts and validates the runtime directory and configuration schema.
2. Load the minimum trusted configuration; never execute arbitrary configuration text.
3. Initialize local identity and policy services.
4. Initialize durable audit storage and verify write availability.
5. Initialize core state store and migration compatibility.
6. Register service health and capability availability.
7. Initialize local voice wake-word service only if configured and permitted.
8. Start optional workers and integrations only when their prerequisites and policies are satisfied.
9. Publish `runtime.ready` with capability and degraded-state metadata.
10. Desktop may attach, detach or reconnect at any time.

If policy or audit cannot be initialized, consequential execution MUST remain disabled. A reduced read-only or safe mode may still start.

## 4. Shutdown and restart

- UI close MUST NOT be interpreted as runtime shutdown.
- User-requested runtime shutdown must first stop accepting new missions, then checkpoint or safely cancel eligible work.
- Each running operation must resolve to completed, failed, cancelled, interrupted or recovery-required.
- Force termination may leave an operation in `unknown/outcome-unverified`; the system must not infer success.
- Restart reconciliation examines leases, execution attempts and durable checkpoints before resuming.
- Automatic restart is bounded with exponential backoff and a circuit-breaker state; repeated crashes must not create a restart loop.

## 5. Runtime state model

`BOOTING → INITIALIZING → READY | DEGRADED | SAFE_MODE → DRAINING → STOPPED`

Exceptional state: `RECOVERY_REQUIRED`.

State transitions must include timestamp, reason code, component health snapshot and correlation ID. A service marked degraded must declare which capabilities are unavailable.

## 6. Health model

Each component reports:
- liveness: process is responsive;
- readiness: dependencies and required invariants are satisfied;
- capability health: individual features available or unavailable;
- resource health: CPU, memory, disk, queue depth and latency;
- dependency health: upstream services and adapters.

A process being alive does not mean it is safe to execute work.

## 7. Worker execution contract

Every worker invocation receives a signed or otherwise integrity-protected execution envelope containing:
- invocation ID and mission/task IDs;
- principal and agent identity;
- approved capability set;
- input references and classification;
- resource/time budget;
- cancellation token;
- policy decision reference;
- approval reference, if required;
- expected output schema;
- idempotency key;
- trace/correlation IDs.

Workers MUST reject missing, expired, mismatched or malformed envelopes. They MUST NOT expand their own capabilities.

## 8. IPC and communication

IPC is transport-neutral. Candidate transports may include local named pipes, loopback HTTP, RPC or message channels; selection is TBD after security and performance testing.

Requirements:
- authenticate local clients; do not assume every local process is trusted;
- validate message size, schema and version;
- bind requests to a principal and session;
- reject replayed or expired approval references;
- use explicit request deadlines and cancellation;
- distinguish command messages from query messages;
- never expose secret material in diagnostic traces.

## 9. Concurrency and resource control

The scheduler MUST account for:
- CPU slots and worker concurrency;
- available RAM and reserved headroom;
- storage headroom and write amplification;
- model/API concurrency and rate limits;
- GPU availability, if any;
- user-interactive latency;
- priority and deadline;
- task criticality and cancellation safety.

The current laptop requires conservative defaults and dynamic backpressure. Resource pressure may pause optional indexing, simulation, rendering detail or proactive discovery. It must not silently disable security or audit.

## 10. Failure modes

| Failure | Required response |
|---|---|
| Desktop crash | Runtime continues; desktop reconnects and reloads projections |
| Voice host crash | Core runtime remains; report wake-word unavailable and restart boundedly |
| Worker crash | Mark attempt interrupted; reconcile before retry |
| Audit store unavailable | Block consequential operations |
| Model provider timeout | Retry only within policy/budget; expose unavailable state |
| Disk low | Stop nonessential writes, preserve audit/recovery reserve, alert |
| Corrupt configuration | Safe mode; preserve prior known-good configuration |
| Repeated startup crash | Circuit breaker and recovery diagnostics |

## 11. Acceptance criteria

- Closing desktop does not stop a permitted background mission.
- Restart does not duplicate a non-idempotent operation.
- A crashed worker cannot report an unverified success.
- Runtime refuses gated execution when policy/audit is unavailable.
- Resource pressure throttles optional tasks before interactive and safety-critical functions.
- A client can reconnect without losing mission identity or event history.
