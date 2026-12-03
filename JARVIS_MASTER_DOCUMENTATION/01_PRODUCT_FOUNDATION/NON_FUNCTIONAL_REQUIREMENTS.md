# Non-Functional Requirements — Canonical Index

**Status:** Approved design baseline; detailed quality attributes and test methods must be maintained in subsystem acceptance specifications. **Implementation authorization:** None.

## Quality attributes
- **NFR-01 Privacy:** local-first defaults, data minimization, explicit transfer gates, data inventory, retention and deletion accounting.
- **NFR-02 Security:** least privilege, explicit approval, isolated workers, secret separation, zero-trust tool execution, tamper-evident audit.
- **NFR-03 Reliability:** single runtime authority, bounded retries, cancellation, checkpoint/recovery, idempotency and truthful degraded states.
- **NFR-04 Performance:** responsive voice turns, streaming where safe, adaptive rendering, resource-aware scheduling and no starvation of safety/runtime.
- **NFR-05 Resource fit:** support constrained Windows hardware through bounded concurrency, memory/CPU budgets and low-resource profiles.
- **NFR-06 Usability:** voice-first conversational interaction, low cognitive load, one useful clarification at a time, contextual workspaces.
- **NFR-07 Accessibility:** keyboard, screen reader, captions/transcripts, reduced motion, high contrast, scalable text and alternative input/output.
- **NFR-08 Explainability:** provenance, confidence rationale, assumptions, decision alternatives and evidence-backed status.
- **NFR-09 Maintainability:** modular boundaries, stable contracts, adapters, versioning, dependency minimization and documented ownership.
- **NFR-10 Portability:** Windows-first desktop baseline with explicit OS/device capability detection; no unsupported cross-platform claims.
- **NFR-11 Interoperability:** versioned APIs/events, validated schemas, idempotency, correlation IDs and controlled integration scopes.
- **NFR-12 Observability:** privacy-filtered logs, metrics, traces, audit events, health and freshness markers.
- **NFR-13 Cost control:** free/low-cost preference, explicit paid-service approval, usage budgets and no silent provider fallback.
- **NFR-14 Integrity:** immutable originals, checksums, provenance, backup verification and controlled migrations.
- **NFR-15 Evolvability:** capability lifecycle, compatibility matrix, migration/rollback and Meta-Architecture proposals.
- **NFR-16 Governance:** no self-authorization, explicit approval, policy separation, human override and auditable changes.

Every NFR requires a measurable target, workload/environment, test method, evidence source and owner before release. Where a threshold has not been measured and approved, mark it TBD rather than inventing a number.
