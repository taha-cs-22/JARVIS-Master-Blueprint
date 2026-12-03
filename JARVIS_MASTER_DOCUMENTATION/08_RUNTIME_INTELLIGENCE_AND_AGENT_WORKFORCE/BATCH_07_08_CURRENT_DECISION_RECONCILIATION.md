# Batch 07–08 Current Decision Reconciliation

**Status:** Current integration guide. **Provenance:** Newly authored. **Implementation authorization:** None.

## Purpose
The Batch 07 and Batch 08 source documents are historical proposed architecture. Later user-approved decisions and expanded subsystem specifications refine or supersede some open questions. OpenCode must read both the source baseline and this reconciliation.

## Current decisions that supersede earlier open items

| Topic | Historical source position | Current approved position |
|---|---|---|
| Runtime startup | UD-03 open; Scheduled Task vs Service to be decided | UD-03 Option A accepted: per-user after-logon Scheduled Task, no pre-logon requirement, 20-second delay |
| UI startup | Background runtime requirement | Runtime starts without auto-opening Desktop |
| Runtime/UI separation | Runtime independent of Desktop | Runtime is sole state owner; UI close/reopen attaches to existing runtime |
| Autonomy | Explicit approval in source architecture | Suggest mode; research/analyze/propose allowed, execution requires explicit approval |
| Agent authority | Agents are workers, not authorities | No self-approval, hidden delegation, scope expansion or policy mutation |
| Memory | Hindsight selected direction, subject to validation | Hindsight adapter + deterministic mock first; real backend/hosting/data transfer require separate approval |
| Model strategy | Provider-neutral/local-first/hybrid | Low-cost/free hosted API models may be used first where data policy permits; paid services and local heavyweight inference deferred unless approved |
| Voice | Egyptian Arabic evaluation required | Egyptian Arabic dialect first-class, cinematic delivery, adaptive technical terminology; local wake-word |
| Visual presentation | Energy Core/Avatar/Hybrid and locked modes | Immersive/Compact/Hidden remain locked; adaptive Energy Core/Avatar/Hybrid affects presentation only |
| City | Virtual Civilization view | City is a projection of runtime/registry state, not a parallel execution authority |
| Product planning | Idea-to-work-package flow | Idea Workspace is collaborative design; explicit approval precedes work-package creation/execution |

## Current implementation gates
- P3 acceptance remains incomplete.
- A host security incident was under investigation; no assumption of containment or host cleanliness is permitted without fresh evidence.
- Windows Sandbox/reboot and host-mutating work remain blocked until the security gate is verified.
- Full-suite green has not been established.
- DODAIOS source changes and Desktop transformation remain separately gated by baseline/dependency audit and explicit approval.

## Required OpenCode behavior
1. Read Batch 07/08 source documents and this reconciliation.
2. Read current ADRs and the relevant detailed subsystem documents.
3. If a historical statement conflicts with a later explicit user decision, follow the later decision and record the conflict in an ADR/change record.
4. Do not infer implementation authorization from architecture approval.
5. Do not resume blocked P3 or host operations without verified safety evidence and explicit approval.
6. Produce bounded work packages and wait for explicit approval before code changes.

## Scope
This reconciliation records design authority and sequencing only. It does not approve code changes, infrastructure selection, dependency installation, spending, external service activation or host modification.
