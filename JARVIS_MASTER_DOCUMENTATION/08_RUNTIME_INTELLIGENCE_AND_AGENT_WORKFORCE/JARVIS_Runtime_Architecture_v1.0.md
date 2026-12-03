# JARVIS Runtime Architecture

**Document ID:** JARVIS-RT-001\
**Version:** 1.0\
**Status:** Proposed architecture baseline --- implementation requires a
separate approval record\
**Date:** 2026-12-02\
**Depends on:** Batch 07 Implementation Blueprint; Quality Gates &
Runtime Acceptance; Work Package & Approval Standard

## 1. Purpose and boundary

Define the long-running execution environment that hosts JARVIS
capabilities independently of the Desktop UI. The runtime is the
operational core; the desktop is a client and visual control surface.
Closing, restarting, or crashing the UI must not implicitly stop the
runtime.

This document is architectural planning. It does not authorize
installing a Windows service/task, changing startup settings, modifying
host security, or deploying code.

## 2. Runtime responsibilities

The runtime owns:
- lifecycle and process supervision;
- authenticated local client connections;
- conversation/session coordination;
- event distribution;
- agent and workflow execution;
- model and tool gateway access;
- policy and approval enforcement;
- memory and knowledge adapters;
- audit, tracing, health, and resource telemetry;
- graceful shutdown and recovery.

The runtime does not own:
- the only copy of user data;
- an independent policy authority inside an LLM;
- permission decisions delegated to memory;
- visual-only presentation state that should be owned by the UI;
- unapproved external actions.

## 3. Logical process topology

Recommended logical separation:
1. **Runtime Supervisor:** process lifecycle, health, restart policy, singleton enforcement.
2. **Core Runtime:** session manager, event bus, workflow coordinator, capability registry.
3. **Governance Plane:** identity, policy evaluation, approval validation, audit decisions.
4. **Execution Plane:** agents, tools, model calls, bounded workers and sandboxes.
5. **Data Plane:** conversation store, memory adapter, knowledge index, configuration.
6. **Desktop Client:** presentation, input, local IPC client, reconnect logic.

These may initially be packaged into fewer processes to reduce
operational complexity. Logical boundaries and contracts should remain
explicit so later separation is possible without a rewrite.

## 4. Runtime lifecycle state machine

States:
- `STOPPED`
- `STARTING`
- `INITIALIZING`
- `READY`
- `DEGRADED`
- `DRAINING`
- `STOPPING`
- `FAILED`

Rules:
- Only one authoritative runtime instance may own a given user profile.
- `READY` requires critical dependencies and policy services to be available.
- Optional capability failure may produce `DEGRADED`, not a false healthy state.
- `DRAINING` rejects new nonessential work while allowing safe completion or cancellation.
- Shutdown must have a bounded deadline and report unfinished work.
- A second launch must attach to the existing instance or return a clear conflict; it must not silently create a duplicate.

## 5. Windows startup architecture decision

The product requirement is background startup after the user signs in,
without automatically opening a Desktop window. Runtime must continue
when the UI closes.

A per-user logon Scheduled Task is a candidate for a user-session
runtime. A Windows Service is a different deployment model with
different session isolation, identity, privilege, and UI constraints.
They are not interchangeable.

Before selecting the mechanism, document:
- whether operation before interactive logon is truly required;
- whether microphone/wake-word access is needed in the interactive user session;
- required access to user profile, encrypted credentials, and desktop session;
- least-privilege identity and task/service ACLs;
- recovery behavior after crash, logout, reboot, and shutdown;
- installation, update, disable, and uninstall semantics.

No startup mechanism is accepted until the relevant architecture
decision and real Windows acceptance tests are complete.

## 6. Desktop connection contract

The UI connects through an authenticated local IPC boundary. The
protocol should support:
- runtime discovery and version negotiation;
- authenticated session establishment;
- health and capability discovery;
- conversation and event streaming;
- explicit user command and cancellation;
- reconnect after UI restart;
- graceful handling of runtime restart;
- bounded message sizes and backpressure.

The UI must never assume that its own in-memory state is the
authoritative runtime state. It should reconstruct its view from runtime
snapshots and event updates.

## 7. Reliability patterns

- **Singleton lock:** profile-scoped, robust to stale lock recovery.
- **Heartbeat:** process and dependency health, with stale detection.
- **Retry/backoff:** bounded exponential backoff with jitter where appropriate.
- **Circuit breaker:** prevent repeated calls to unavailable providers.
- **Bulkheads:** isolate voice, model, UI, and background workloads.
- **Bounded queues:** reject, defer, or shed low-priority work instead of unbounded memory growth.
- **Cancellation:** propagate cancellation through workflow, agent, tool, and model layers.
- **Idempotency:** consequential commands require idempotency keys and recorded outcomes.
- **Recovery:** restart from durable state; do not replay external side effects blindly.

## 8. Security boundaries

- Bind local IPC to the intended user/session and validate peer identity.
- Do not expose an unauthenticated network listener by default.
- Store secrets in OS-protected credential storage where practical.
- Keep provider secrets out of logs, prompts, traces, and agent-visible files.
- Use least privilege for process identity and filesystem access.
- Separate policy evaluation from model-generated reasoning.
- Require explicit approval for consequential operations.
- Treat IPC payloads and retrieved content as untrusted input.

## 9. Observability

Every operation should carry:
- correlation ID;
- session ID;
- actor/agent identity;
- work package and approval references when applicable;
- capability/tool identifier;
- policy decision;
- start/end timestamps;
- outcome and error category;
- resource measurements where available.

Logs should be structured, privacy-aware, and redact secrets.
User-visible diagnostics should explain what failed without exposing
credentials or sensitive internal content.

## 10. Resource management

On constrained hardware:
- use bounded concurrency;
- prioritize interactive voice/UI work;
- throttle background indexing and learning;
- unload idle models when safe;
- stream large results rather than buffering everything;
- support quality tiers and reduced visual fidelity;
- avoid requiring local heavyweight inference for every task.

Resource scheduler inputs include CPU, RAM, storage headroom, thermal
state where available, active workload, model footprint, and
user-configured limits.

## 11. Acceptance tests

At minimum, implement the Batch 07 runtime lifecycle matrix: login,
reboot, UI close/reopen, controlled crash, repeated crash, logout,
shutdown, resource load, and orphan-process checks. Evidence must be
captured on the actual target Windows installation. Compilation and unit
tests alone are insufficient.

## 12. Open decisions

- UD-02: obtain exact definition, evidence, options, and recommendation from the current engineering record; do not infer its meaning.
- UD-03: explicitly decide user-session logon runtime versus service/broker architecture based on the real pre-logon requirement.
- Runtime packaging and IPC transport.
- Credential storage mechanism.
- Recovery limits and resource budgets.

## 13. Non-goals

This architecture does not authorize a service installation, task
registration, firewall change, administrator privilege, remote access,
or automatic execution of user actions.
