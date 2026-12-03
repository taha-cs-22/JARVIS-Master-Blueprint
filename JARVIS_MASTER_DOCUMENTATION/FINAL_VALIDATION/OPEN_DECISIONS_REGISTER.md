# Open Decisions Register

| ID | Topic | State | Required action |
|---|---|---|---|
| OD-001 | Raw Batch 01–08 ZIP import to GitHub | Not required for source use; not performed | Preserve archive hashes and source access; import only if a repository-local archive copy is explicitly desired |
| OD-002 | Source-to-decision reconciliation | CLOSED for registered Batch 01–08 source set | Batch 01–06 source blocks have explicit canonical dispositions; Batch 07–08 ten Markdown source documents were manually content-reconciled with substantive content preserved and formatting/serialization differences only (byte identity not claimed). Batch 01 JSON manifest verified 11/11; Batch 02 manifest 13/13; Batch 03: 311/311 distinct blocks (298 new specs + 13-block index version), new-document manifest 10/10; Batch 04/05/06 manifests verified. Eleven owner decisions OD-031/OD-032 remain open separately. |
| OD-003 | Realtime voice framework | Candidate only | Benchmark Pipecat vs LiveKit |
| OD-004 | Egyptian Arabic STT/TTS selection | Candidate only | Benchmark engines on consented dialect set |
| OD-005 | Model/provider roster | Dynamic | Review quality, privacy, terms, cost, data classes |
| OD-006 | Real Hindsight backend | Adapter/mock first | Separate data-egress/hosting approval |
| OD-007 | Vector database | Conditional | Prove need and resource fit |
| OD-008 | Device trust protocol | Design baseline | Threat model and enrollment UX validation |
| OD-009 | City rendering stack | Not selected | Prototype/performance/license review |
| OD-010 | Host security validation and P3 gate | Blocked pending separate read-only validation review | Review the separate host validation report; keep incident evidence outside this repository; require explicit approval before P3/Sandbox resumption |
| OD-011 | P3 final acceptance | Incomplete | Exact acceptance report after safety gate |
| OD-012 | Implementation sequence | Design only | Separate implementation approval |
| OD-013 | Machine-readable schemas | 47 schemas published; 47/47 JSON parse and declare Draft 2020-12 | Meta-schema validation, internal reference resolution, instance fixtures, cross-field invariants and migration tests |
| OD-014 | Per-building capability decomposition | In progress | Validate all building facilities, service interfaces, and IDs |
| OD-015 | Specialist references and benchmark fixtures | Pending | Curate licensed/consented references and held-out datasets |
| OD-016 | Final cross-document validation | Pending | Run link, ID, dependency, and consistency checks |
| OD-017 | Complete API/event contracts | Baseline published | Define concrete endpoint/event catalog and consumer compatibility tests |
| OD-018 | Device enrollment and trust root | Design baseline | Select key storage and revocation mechanism after threat review |
| OD-019 | Final release snapshot | Pending | Generate checksums, validate all links and schemas, human release review |
| OD-020 | Target-hardware performance baseline | Planning baseline only | Re-measure CPU/RAM/disk/GPU and thermal behavior before selecting local models or rendering technology |
| OD-021 | Product Factory operating profile | Approved design; implementation pending | Preserve Idea Workspace approval boundary and require a scoped work package before building factory automation |
| OD-022 | Optional speaker recognition / voice identity | Explored; not approved or locked | Ask for explicit product decision before enrollment, biometric processing or implementation; keep disabled meanwhile |
| OD-023 | Desktop framework and DODAIOS shell reuse | Existing shell is preferred reuse candidate; exact fit pending audit | Baseline current code and dependencies; preserve window lifecycle, Windows integration, settings, events, notifications, hotkeys and backend connectivity where proven |
| OD-024 | Database/storage stack | Open | Inspect current repository data needs, migration and resource fit before selecting production backend |
| OD-025 | Event transport | Open | Compare in-process/outbox/local IPC and broker only against measured delivery/recovery needs |
| OD-026 | Windows IPC technology | Open | Prototype authenticated local IPC and lifecycle behavior on target OS |
| OD-027 | Installer/update mechanism | Open | Audit existing DODAIOS packaging and Windows deployment before selecting a new installer |
| OD-028 | Quantitative performance budgets | Open | Benchmark actual hardware and workloads before fixing thresholds |
| OD-029 | Local model runtime | Open/deferred | Evaluate model quality, hardware fit, offline value, license and privacy before adoption |

| OD-030 | Cloud provider topology | Open/deferred; no topology selected | Preserve local-first operation; evaluate privacy, data residency, egress, reliability, latency, cost and operational burden only if a demonstrated need exists. Any cloud deployment requires separate explicit user authorization. This carries forward historical JARVIS-OPEN-010. |

| OD-031 | Batch 02 City district-count semantics | Open — owner clarification required | Product-approved direction is 12 principal districts plus Expansion Frontier, but Batch 02/current registry enumerate JVC-00 through JVC-12 plus JVC-∞. Confirm whether JVC-00 Central Citadel is a hub outside the 12-principal count or whether the registry taxonomy must change. Preserve all IDs; do not renumber/delete/merge/reclassify before approval. |

| OD-032 | Spatial entity/building identifier format | Open — owner clarification required | Batch 02 historical source embeds neighborhood/complex segments in building IDs; current canonical convention uses district-scoped building IDs with parent/neighborhood IDs stored separately. Confirm canonical ID versus navigational path/alias semantics. Preserve existing IDs; no bulk migration or renaming pending approval. |


## Batch 90 status note

OD-002 is closed for the registered historical Batch 01–08 source set. This does not close OD-031/OD-032, technology-selection decisions, host security/P3 gates or independent final repository validation.
