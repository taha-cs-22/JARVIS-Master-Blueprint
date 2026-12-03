# Phase 07 Risks and Architecture Decisions

**Status:** Open risk register.

| Risk | Impact | Mitigation / decision |
|---|---|---|
| Framework overlaps core runtime | Split authority | Adapter-only; one owner per service |
| License incompatibility | Legal/release risk | Verify exact version and transitive licenses |
| Hidden telemetry/data egress | Privacy breach | Network/data-flow review; deny by default |
| Broad tool permissions | Unauthorized actions | JARVIS action gate remains authoritative |
| Excessive dependencies | Fragility/resource pressure | Benchmark and justify each dependency |
| Vendor API drift | Runtime breakage | Version pin, adapter tests, fallback |
| Hardware overload | UI/voice degradation | Resource budget and concurrency caps |
| False confidence from demos | Bad adoption decision | Reproducible benchmarks and negative controls |

No candidate is selected by this register. Each adoption requires a separate ADR and approval.
