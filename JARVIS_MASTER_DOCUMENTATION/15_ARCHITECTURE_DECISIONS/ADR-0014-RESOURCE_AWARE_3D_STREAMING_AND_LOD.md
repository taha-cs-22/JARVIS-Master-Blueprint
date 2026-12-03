# ADR-0014 — Resource-Aware 3D Streaming and Level of Detail

**Status:** Baseline. **Implementation authorization:** None.  
**Historical source:** JARVIS-ADR-019.

## Context
City is logically infinite, while the target desktop has constrained CPU, RAM, integrated graphics and storage.

## Decision
Use on-demand region/asset streaming, level of detail, culling, instancing, caching and adaptive quality. The complete world model persists logically; only the active view and required assets load.

## Priority
Safety/governance, voice/runtime, approved work and mission cancellation outrank rendering. Under pressure reduce detail, effects, animation and background ambience before core interaction.

## Consequences
Define region boundaries, asset budgets, lifecycle/eviction, cache policy, freshness indicators and reproducible rendering benchmarks. Do not select a renderer before target-hardware evaluation.

## Acceptance
Bounded memory/frame time across City scales, streaming without identity loss, low-resource fallback and no voice/runtime starvation.
