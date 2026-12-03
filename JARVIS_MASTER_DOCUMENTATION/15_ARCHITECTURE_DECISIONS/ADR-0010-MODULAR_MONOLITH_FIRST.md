# ADR-0010 — Modular Monolith First

**Status:** Proposed; not accepted as an implementation lock. **Implementation authorization:** None.  
**Historical source:** JARVIS-ADR-015.

## Context
JARVIS targets a constrained local Windows desktop. Distributed services add operational/resource overhead, while clear module boundaries and replaceable adapters remain essential.

## Proposed decision
Begin with a modular monolith or a small set of bounded local processes, explicit internal contracts and adapters. Extract services/processes only where measured isolation, reliability, security, performance or scaling needs justify it.

## Alternatives
- Microservices-first: not recommended absent measured need.
- One unstructured monolith: rejected because it obscures ownership and authority.
- Separate process for every logical domain: deferred until evidence supports it.

## Consequences
Module ownership, dependency direction, event contracts, state ownership and test boundaries must be explicit even if modules share a process. Runtime/UI separation remains mandatory; topology cannot bypass governance.

## Required validation
Inspect DODAIOS architecture/dependencies; measure startup/idle memory; identify failure/isolation needs; compare IPC and in-process alternatives; document migration/rollback. Revisit only after evidence.
