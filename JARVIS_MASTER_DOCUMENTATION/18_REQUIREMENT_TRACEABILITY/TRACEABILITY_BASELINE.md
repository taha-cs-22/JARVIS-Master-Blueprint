# Requirement Traceability — Baseline

**Status:** Initial mapping; expanded with every documentation batch.  
**Provenance:** Newly authored.

| Requirement ID | Requirement | Design source | Acceptance evidence |
|---|---|---|---|
| REQ-001 | Voice-first conversational workflow | Product vision; voice experience | End-to-end voice conversation tests |
| REQ-002 | Local wake word and post-logon startup | Runtime lifecycle | Startup/reconnect/wake tests |
| REQ-003 | Suggest autonomy and explicit approval | Governance model; ADR-0001 | Denial, stale approval, scope-boundary tests |
| REQ-004 | Egyptian Arabic first-class | Voice experience | Dialect WER/task success and human review |
| REQ-005 | Locked Immersive/Compact/Hidden modes | Visual presence | UI mode and no-auto-open tests |
| REQ-006 | Adaptive Energy Core/Avatar/Hybrid presentation | Visual presence | Override/resource/policy invariance tests |
| REQ-007 | Idea Workspace approval boundary | Visual presence | No task creation/execution before approval |
| REQ-008 | City is runtime projection | City blueprint | Data provenance and no-fabricated-state tests |
| REQ-009 | Bounded agent delegation | Agent workforce | Permission ceiling and budget tests |
| REQ-010 | Personal data sovereignty | Memory/data sovereignty | Export/delete/access/retention tests |
| REQ-011 | Evidence provenance and temporal validity | Evidence provenance | Source trace, stale/contradiction tests |
| REQ-012 | Reality branches and systemic risk | Versioning/risk | Branch isolation and scenario-only tests |
| REQ-013 | Resource-aware operation | Master architecture | Constrained hardware benchmarks |
| REQ-014 | Fail-closed governance | Governance model | Policy/audit/approval outage tests |
