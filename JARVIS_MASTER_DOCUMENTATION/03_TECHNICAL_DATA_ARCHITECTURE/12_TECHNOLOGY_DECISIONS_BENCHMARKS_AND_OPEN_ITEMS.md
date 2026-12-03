# Technology Decisions, Benchmarks & Open Items

**Document ID:** JVC-TA-012  
**Status:** Decision register — options are not selections

## 1. Purpose

Prevent accidental technology lock-in. This register lists areas requiring evidence, acceptance thresholds and a formal Architecture Decision Record (ADR).

## 2. Open technology decisions

| ID | Area | Candidates to evaluate | Evidence required |
|---|---|---|---|
| TBD-DB-01 | Transactional store | Embedded relational, local server DB | Reliability, migration, concurrency, backup |
| TBD-SEARCH-01 | Lexical search | Built-in DB search, dedicated search engine | Exact-match quality, indexing cost |
| TBD-VEC-01 | Vector index | Embedded/local vector index, DB extension, service | Recall, memory, rebuild time |
| TBD-GRAPH-01 | Knowledge graph | Relational graph model, graph database | Traversal needs, operational cost |
| TBD-EVENT-01 | Event transport | In-process, local durable queue, broker | Durability, complexity, recovery |
| TBD-IPC-01 | Local IPC | Named pipes, loopback API, RPC | Auth, latency, Windows support |
| TBD-3D-01 | 3D renderer | Lightweight desktop renderer options | Vega performance, LOD, memory |
| TBD-STT-01 | Speech recognition | Local and hosted candidates | Egyptian Arabic WER, latency, privacy |
| TBD-TTS-01 | Speech synthesis | Local and hosted candidates | Natural Egyptian Arabic, prosody, latency |
| TBD-MDL-01 | Model providers | Hosted APIs and local servers | Quality, price, privacy, availability |
| TBD-OBS-01 | Telemetry stack | Lightweight local instrumentation | Overhead, export, redaction |
| TBD-SEC-01 | Secret storage | OS-protected credential mechanisms | Windows compatibility, recovery |

## 3. Benchmark principles

- Test on the actual target laptop and representative workloads.
- Record software versions, hardware, power mode and thermal conditions.
- Include cold-start and sustained-run behavior.
- Measure median and tail latency, RAM, CPU, disk growth and failure recovery.
- Use fixed datasets and reproducible prompts.
- Include Egyptian Arabic audio recorded under realistic noise conditions.
- Test privacy and data residency, not just model quality.
- Record failed tests and limitations; do not cherry-pick best runs.

## 4. Baseline resource envelope

The current laptop is a constrained baseline, not a universal ceiling. Initial prototypes should target:
- idle background overhead low enough not to disrupt normal desktop use;
- bounded RAM and CPU per optional subsystem;
- graceful reduction in city visual detail;
- pause/resume for indexing and simulation;
- no dependency on NVIDIA/CUDA;
- configurable storage roots and strict disk reserve.

Numeric budgets must be set from measurement. Do not invent arbitrary performance guarantees before profiling.

## 5. Selection scorecard

Score each candidate against:
1. correctness and feature fit;
2. Windows support and maintenance;
3. resource footprint;
4. security and isolation;
5. data portability;
6. backup/restore and migration;
7. observability;
8. ecosystem maturity;
9. license and total cost;
10. reversibility.

A candidate with a high feature score but unacceptable resource or security behavior must not be selected.

## 6. ADR workflow

`Proposal → Alternatives → Prototype → Benchmark → Security/Privacy Review → Decision → Migration Plan → Approval → Implementation`

Each ADR includes context, decision drivers, alternatives, evidence, consequences, risks, rollback, status and approver. A benchmark result alone is not implementation authorization.

## 7. Open architectural questions

- Which services must be separate processes in the first release?
- What is the minimum offline capability set?
- Which records require immutable audit retention?
- What are the concrete data retention periods?
- Which model tasks may use hosted providers by classification?
- What is the required local 3D frame-rate and visual quality target?
- Which integration categories are in initial scope?
- What is the restore-time objective for core state?
- How should user-controlled memory correction propagate to derived knowledge?
- Which mission classes require independent QA by default?

## 8. Acceptance criteria

- Every technology choice has an ADR and evidence.
- No benchmark is treated as authorization to install or configure.
- The selected baseline can run on the target hardware or has a clearly documented remote dependency.
- Data export and migration are considered before lock-in.
- Open questions have owners and resolution gates in the implementation plan.
