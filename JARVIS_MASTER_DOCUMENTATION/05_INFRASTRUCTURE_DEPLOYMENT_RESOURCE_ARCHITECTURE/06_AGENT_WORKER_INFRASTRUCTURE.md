# Agent Worker Infrastructure
**Document ID:** JAR-INF-WORKER-007

## 1. Purpose
Define the runtime substrate for specialized agents and mission workers while ensuring that agent identity never implies unrestricted authority.

## 2. Logical agent versus worker
An **Agent** is a governed identity and capability profile: role, skills, knowledge scope, memory access, model profile, allowed tools, budget, and audit history. A **Worker** is an ephemeral or reusable execution instance leased to perform a bounded task. Multiple agents may share a compatible worker runtime only when identity and permission contexts remain isolated.

## 3. Worker architecture
- **WRK-COMP-01 Worker Broker:** creates and terminates workers.
- **WRK-COMP-02 Capability Binder:** grants the minimum task-scoped capabilities.
- **WRK-COMP-03 Execution Sandbox:** enforces filesystem, network, process, and time limits.
- **WRK-COMP-04 Task Context Loader:** supplies minimized, provenance-aware context.
- **WRK-COMP-05 Result Validator:** validates schemas, artifacts, and evidence.
- **WRK-COMP-06 Lease Manager:** tracks heartbeat, expiry, revocation, and cleanup.

## 4. Normative requirements
- **WRK-REQ-001 MUST:** every worker MUST be bound to one task/mission context and a scoped identity.
- **WRK-REQ-002 MUST:** workers MUST receive only required tools and data.
- **WRK-REQ-003 MUST:** worker processes MUST have explicit resource and execution ceilings.
- **WRK-REQ-004 MUST:** worker output MUST be validated before it enters authoritative state.
- **WRK-REQ-005 MUST:** worker cancellation and capability revocation MUST be supported.
- **WRK-REQ-006 MUST:** worker memory/context MUST not be shared across identities by default.
- **WRK-REQ-007 MUST:** a worker MUST NOT approve its own plan, elevate its permissions, or self-authorize a follow-up task.
- **WRK-REQ-008 SHOULD:** workers SHOULD be disposable and reproducible where task semantics allow.

## 5. Worker contract
Input: task ID, mission ID, agent identity, permitted capability list, data scope, resource budget, deadline, cancellation token, context references, output schema. Output: status, structured result, evidence references, resource usage, warnings, artifact hashes, and proposed next steps. A proposed next step is a recommendation only.

## 6. Isolation levels
Candidate levels:
- process isolation with restricted tokens and ACLs;
- Windows Job Objects for resource and process-tree controls;
- AppContainer or other OS sandbox facilities where compatible;
- container-based workers where the platform and daemon are available;
- remote disposable workers for approved cloud tasks.
No one mechanism is selected. The required isolation level is based on tool risk and data sensitivity; high-risk tools need stronger isolation and security testing.

## 7. Failure handling
Worker timeout → revoke lease and terminate within a bounded grace period. Worker crash → preserve logs and mark attempt failed. Untrusted artifact → quarantine. Partial side effects → reconcile using idempotency keys and operation journal. If side-effect status is unknown, require human review rather than blind retry.

## 8. Observability and acceptance
Track worker creation latency, execution duration, memory peak, CPU, network, tool calls, capability denials, crash count, cancellation latency, and cleanup success.
- **WRK-ACC-001:** worker cannot access undeclared paths or tools.
- **WRK-ACC-002:** revocation prevents subsequent privileged operations.
- **WRK-ACC-003:** worker resource ceilings are enforced.
- **WRK-ACC-004:** untrusted output cannot alter authoritative policy or approvals.
- **WRK-ACC-005:** retries are safe or explicitly blocked when side effects are uncertain.

## 9. Open decisions
Select isolation mechanisms through threat-model-driven prototypes. Benchmark startup overhead, compatibility, filesystem/network controls, observability, and failure containment on supported Windows versions.
