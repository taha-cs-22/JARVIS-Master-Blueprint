# Master Dependency and Delivery Sequence

**Status:** Proposed implementation sequence. Every phase requires separate explicit authorization.

## Gate 0 — Trustworthy baseline
Repository integrity, host safety, reproducible setup, secret scan, dependency inventory, measured tests, rollback baseline. Do not proceed while security incident or environment blocker remains unresolved.

## Gate 1 — Runtime and control plane
Singleton runtime, session model, identity, policy, approval verifier, action gate, audit, resource budgets, deterministic mocks, IPC.

## Gate 2 — Desktop and voice alpha
Reuse existing desktop shell where appropriate after audit; voice adapters; local wake; conversation; approvals; activity; reconnect. No automatic UI opening.

## Gate 3 — Model and knowledge foundation
Model gateway, provider normalization, memory adapter, provenance, knowledge verification, temporal context, retrieval access controls.

## Gate 4 — Missions and workforce
Work-package schema, scheduler, bounded agents, tool registry, cancellation, budgets, independent verification, artifact review.

## Gate 5 — City and Idea Workspace
Runtime-derived City projection, district/building registry, visual modes, adaptive presentation, collaborative Idea Workspace, accessible navigation.

## Gate 6 — Specialist worlds
Professional curricula, safe labs, threat protection, engineering lab, venture studio, research, Personal OS, opportunity discovery.

## Gate 7 — Simulation and evolution
Digital twins, reality branches, systemic risk, capability lifecycle, meta-architecture proposals, knowledge preservation.

## Gate 8 — Productization
Installer/update/recovery, performance, accessibility, security, release documentation, support, and acceptance.

Later gates cannot bypass earlier trust, identity, audit, data, or resource prerequisites. Scope changes require an approved ADR. Dates are not commitments until estimated and approved.
