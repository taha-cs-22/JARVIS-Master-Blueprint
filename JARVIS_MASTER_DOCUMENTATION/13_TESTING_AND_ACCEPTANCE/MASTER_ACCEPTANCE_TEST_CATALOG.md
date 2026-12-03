# Master Acceptance Test Catalog

**Status:** Test design only; no execution results claimed.

Product: voice-first conversation; Egyptian Arabic/code-switching; local wake; false wake; barge-in; TTS interruption; locked visibility modes; Hidden no-auto-open; adaptive presentation invariance; Idea Workspace approval; accessible alternatives.

Runtime: singleton; startup delay; UI attach/reconnect; crash recovery; event ordering; idempotency; cancellation; provider outage; IPC authentication; bounded queues; graceful shutdown.

Governance/security: Suggest mode; exact approval scope; requester cannot approve; expiry/revocation; deny on ambiguity; tool allowlists; data egress; secrets redaction; audit integrity; prompt injection in retrieved content; policy/audit outage fail-closed.

Data/knowledge: memory scope isolation; provenance; freshness; contradiction handling; export/correction/deletion; temporal validity; branch isolation; no sensitive cross-device leakage.

Agents/operations: permission ceiling; budget enforcement; scheduler fairness; dependency failure; independent verification; partial completion; safe cancellation; no self-approval.

City/visual: every building maps to registry ID; live/simulated distinction; no ghost agents; stale read-model indicators; rendering cannot mutate runtime; low-resource mode; reduced motion.

Simulation/evolution: reproducible scenario; production read-only; uncertainty disclosure; branch semantic diff; systemic cascade; meta-architecture cannot modify policy or approve itself.

Infrastructure/recovery: backup integrity; restore rehearsal; disk pressure; network loss; device revocation; provider rate limit; low RAM; integrated GPU; update rollback.

Every test record contains ID, requirement, environment, exact build/commit, fixture hash, steps, expected/actual result, evidence references, severity, pass/fail/skip, reviewer, and date. A skipped test is not a pass.
