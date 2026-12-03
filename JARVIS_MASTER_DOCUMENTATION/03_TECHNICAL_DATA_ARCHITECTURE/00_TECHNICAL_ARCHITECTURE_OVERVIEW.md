# Technical and Data Architecture Overview

**Status:** APPROVED DESIGN — target specification. **Provenance:** Newly authored integration, not an imported Batch 04 original. **Implementation authorization:** None.

## Scope
Defines runtime, service, data, memory, knowledge, event, model, agent, API/IPC, storage, and observability boundaries. It refines the Master System Architecture without changing its authority model.

## Architectural rules
- One runtime authority and one control plane.
- Modular monolith/process separation only where lifecycle, security, or resource isolation justifies it; do not default to microservices.
- Typed, versioned contracts at process and persistence boundaries.
- Event-driven communication for lifecycle notifications; synchronous request/response for bounded queries and commands.
- Derived indexes are rebuildable and never outrank authoritative records.
- Model and tool outputs are untrusted inputs.
- Every consequential action is policy-checked and audit-correlated.
- Resource use is measured and budgeted on target hardware.

## Technical layers
Desktop/voice clients → authenticated local IPC/API → runtime session and orchestration → policy/approval/action gate → tool/agent adapters → persistence and external providers. Observability spans each layer without storing secrets.

## Deployment posture
Local-first Windows desktop, per-user runtime after logon, no pre-logon requirement, UI independently attachable. External APIs are optional bounded dependencies. No paid or heavyweight infrastructure is selected by this document.

## Required design artifacts
Service catalog, domain model, event catalogue, API/IPC contracts, memory and knowledge boundaries, provider profiles, failure matrix, resource budgets, data retention rules, threat model, test/acceptance catalogue, migration and rollback plan.
