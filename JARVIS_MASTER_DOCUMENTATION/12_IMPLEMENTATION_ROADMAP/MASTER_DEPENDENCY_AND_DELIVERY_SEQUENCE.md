# Master Dependency and Delivery Sequence

**Status:** Proposed implementation sequence. Every phase requires separate explicit authorization. This is a dependency map, not a calendar commitment.

## Gate 0 — Trustworthy baseline and host safety
**Prerequisites:** Security incident containment and host assessment; clean repository baseline; user data preserved.  
**Work:** Verify repository/branch/working tree; secret scan; dependency inventory; baseline tests; host health; disk/resource headroom; recovery/rollback baseline.  
**Exit:** Evidence-backed host safety decision, reproducible environment, no unresolved critical security blocker. Do not proceed while the incident or environment blocker remains unresolved.

## Gate 1 — Runtime and control plane
**Prerequisites:** Gate 0; service ownership and contracts.  
**Work:** Singleton runtime, session model, identity, policy, approval verifier, action gate, audit, resource budgets, deterministic mocks, protected IPC, event envelopes.  
**Exit:** Negative authorization tests, no self-approval, audit continuity, cancellation, restart reconciliation, single runtime owner.

## Gate 2 — Desktop and voice alpha
**Prerequisites:** Runtime/IPC contracts and device/privacy model.  
**Work:** Reuse existing desktop shell only after repository audit; voice adapters; local wake; conversation; approvals; reconnect; accessibility.  
**Exit:** Egyptian Arabic benchmark baseline, interruption, no auto-open UI, locked visibility modes, Hidden behavior, no runtime duplication.

## Gate 3 — Model and knowledge foundation
**Prerequisites:** Data classification, provider policy, schemas, provenance.  
**Work:** Model gateway, provider normalization, mock provider, memory adapter, provenance, knowledge verification, temporal context, retrieval access controls.  
**Exit:** Data egress tests, source lineage, stale/contradiction handling, provider outage and fallback policy tests.

## Gate 4 — Missions and workforce
**Prerequisites:** Runtime, control plane, schemas, scheduler/resource manager.  
**Work:** Work-package lifecycle, scheduler, bounded agents, tool registry, cancellation, budgets, independent verification, artifact review.  
**Exit:** Permission ceiling, approval binding, resource enforcement, no hidden delegation, deterministic golden tasks.

## Gate 5 — City and Idea Workspace
**Prerequisites:** Runtime read models, capability/building registry, event projection and accessibility.  
**Work:** City projection, district/building registry, locked visibility modes, adaptive presentation, collaborative Idea Workspace, accessible navigation.  
**Exit:** Registry-to-render parity, no fabricated metrics/agents, no City execution bypass, low-resource mode.

## Gate 6 — Specialist capabilities
**Prerequisites:** Agent/work-package controls, domain curricula, lab isolation and benchmark governance.  
**Work:** Professional curricula, safe labs, defensive threat protection, engineering lab, venture studio, research, Personal OS, opportunity discovery.  
**Exit:** Reproducible domain benchmarks, safety boundaries, data governance, human review.

## Gate 7 — Simulation and evolution
**Prerequisites:** Verified source data, graph, versioning, branch isolation, decision records.  
**Work:** Digital twins, reality branches, systemic risk, capability lifecycle, Meta-Architecture proposals, knowledge preservation.  
**Exit:** Production read-only simulation, deterministic lineage, no self-approval or permission mutation.

## Gate 8 — Productization and release
**Prerequisites:** Prior gates accepted; support, update, recovery and packaging plans.  
**Work:** Installer/update/recovery, performance, accessibility, security hardening, release docs, support.  
**Exit:** Full test/security/accessibility/recovery evidence, rollback, human release approval.

## Dependency rules
Later gates cannot bypass earlier trust, identity, audit, data or resource prerequisites. A failed gate blocks dependent work. Scope changes require an ADR and explicit approval. Dates and estimates are not commitments until measured and approved.
