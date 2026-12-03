# Master Acceptance Test Catalog

**Status:** Test design only; no execution results claimed.

## Product and experience
Voice-first natural conversation; Egyptian Arabic/code-switching; local wake; false wake; barge-in; TTS interruption; locked visibility modes; Hidden no-auto-open; adaptive presentation invariance; Idea Workspace approval; accessible alternatives.

## Runtime and architecture
Singleton; startup delay; UI attach/reconnect; crash recovery; event ordering; idempotency; cancellation; provider outage; IPC authentication; bounded queues; graceful shutdown.

## Governance and security
Suggest mode; exact approval scope; requester cannot approve; approval expiry/revocation; deny on ambiguity; tool allowlists; data egress; secrets redaction; audit integrity; prompt injection in retrieved content; policy/audit outage fail-closed.

## Data and knowledge
Memory scope isolation; provenance; source freshness; contradiction handling; export/correction/deletion; temporal validity; branch isolation; no sensitive cross-device leakage.

## Agents and operations
Agent permission ceiling; budget enforcement; scheduler fairness; dependency failure; independent verification; partial completion; safe cancellation; no self-approval.

## City and visual engine
Every building maps to a registry ID; live/simulated distinction; no ghost agents; stale read-model indicators; city rendering cannot mutate runtime; low-resource mode; reduced motion.

## Simulation and evolution
Reproducible scenario; production read-only; uncertainty disclosure; branch semantic diff; systemic cascade; meta-architecture cannot modify policy or approve itself.

## Infrastructure and recovery
Backup integrity; restore rehearsal; disk pressure; network loss; device revocation; provider rate limit; low RAM; integrated GPU; update rollback.

Each test record contains ID, requirement, environment, exact build/commit, fixture hash, steps, expected and actual result, logs/artifact references, severity, pass/fail/skip, reviewer, and date. A skipped test is not a pass.
