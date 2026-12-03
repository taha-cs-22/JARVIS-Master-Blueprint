# Phase 07 — Repository Reuse, Technology Evaluation and Adoption Governance

**Status:** Research/design framework. **No candidate is approved for installation or production adoption.**  
**Implementation authorization:** None. **Source posture:** Candidate claims must be freshly verified before any decision.

## 1. Objective
Reuse mature external components only where they improve JARVIS without replacing its identity, runtime ownership, policy/approval control plane, memory semantics, or City/Experience architecture. Reuse is selective: adopt dependency, wrap behind adapter, extract a small attributed pattern, study as reference, defer or reject.

Popularity, a compelling demo, an agent framework's autonomy mode, or an attractive UI is not sufficient evidence for adoption.

## 2. Existing DODAIOS reuse boundary
The current DODAIOS desktop shell is a preferred reuse candidate, not permission to refactor it immediately. First establish a baseline and dependency/architecture map. Preserve proven window lifecycle, Windows integration, settings, events, notifications, hotkeys and backend connectivity where evidence supports reuse. The intended transformation is to replace the chat UI while retaining useful shell/runtime integration. Do not modify DODAIOS until a dedicated Desktop Reuse & Transformation Audit and a separately approved work package exist. This audit is planned after P3 safety/acceptance gates.

## 3. Non-negotiable JARVIS boundaries
- JARVIS remains the product owner and architectural authority; external projects are components.
- One runtime authority owns durable mission/audio/scheduler state.
- Every agent/tool action passes JARVIS identity, policy, approval, budget and audit gates.
- Suggest autonomy cannot be overridden by framework settings or agent prompts.
- Memory backends are behind the JARVIS-owned adapter; no competing cumulative-memory authority.
- Provider routing cannot silently widen data egress or cost.
- City remains a runtime projection; visual frameworks cannot create fake operational state.
- All candidate execution occurs in isolated, bounded workspaces.
- No install, model download, external account, paid subscription, service deployment or host configuration change without explicit approval.

## 4. Candidate register — current state
| Candidate | Potential role | State | Mandatory evaluation |
|---|---|---|---|
| OpenJarvis | Selective agent/tool/memory/scheduler/telemetry patterns | Candidate/reference only | Exact commit, license/notices, architecture overlap, tool permissions, data egress, dependency tree, Windows support, resource cost |
| Hindsight | Long-term memory backend behind adapter | Adapter direction; real backend deferred | Data model, provenance, deletion, retention, hosting, privacy, operational burden, adapter conformance |
| Pipecat | Real-time voice pipeline | Candidate | Compare with LiveKit on Egyptian Arabic, barge-in, latency, CPU/RAM, Windows support, reliability |
| LiveKit Agents | Real-time voice pipeline | Candidate | Same benchmark as Pipecat; assess cloud/local modes and data transfer |
| openWakeWord | Local wake-word detection | Candidate | False accept/reject, local processing, CPU/RAM, model/license, microphone privacy |
| faster-whisper | STT | Candidate | Egyptian dialect WER/semantic accuracy, latency, CPU/RAM, model size/license |
| OpenHands SDK | Software engineering agent execution | Candidate | Workspace isolation, filesystem/network scope, approval hooks, resource ceilings, tool provenance |
| Qdrant | Vector retrieval | Conditional | Demonstrate retrieval improvement over SQLite/FTS/simple embedding store; resource and deployment cost |
| Composio | External app integrations | Conditional | Connector scopes, credential model, telemetry, data egress, revocation and supply-chain review |

No license, maintenance, feature, performance or security claim in this register should be treated as currently verified. Verify the exact candidate version/commit and primary sources during evaluation.

## 5. Evaluation dossier
Every candidate gets a dossier with:
1. Exact repository/package, owner, version/tag/commit and retrieval date.
2. License file, SPDX expression, attribution and transitive license obligations.
3. Maintainer activity, release cadence, issue response, governance and bus-factor risk.
4. Dependency tree, vulnerability/advisory review, build scripts and install-time behavior.
5. Architecture, extension points, state ownership, data model and API contracts.
6. Tool execution model, permission checks, sandboxing, credential access and prompt-injection defenses.
7. Network endpoints, telemetry, analytics, default bind addresses and data-egress map.
8. Data classes processed, retention/deletion semantics, training use and external processors.
9. Windows compatibility, supported Python/Node versions, CPU/RAM/disk/GPU requirements.
10. Latency, quality, reliability, concurrency, failure and recovery benchmark.
11. Integration cost, adapter complexity, upgrade burden, rollback and exit strategy.
12. Decision: adopt, adapter, extract, reference, defer or reject; rationale and owner.

Unknown information is marked unknown; it is not assumed safe.

## 6. Adapter contract
Every external component is wrapped behind a JARVIS-owned adapter. Contract fields include stable adapter ID/version; typed inputs/outputs; principal and scope; data classification; allowed operations; timeout; cancellation; retry/idempotency; error normalization; telemetry/audit correlation; compatibility; resource budget; conformance fixtures; and fallback behavior.

Adapters must fail closed when identity, policy, audit or scope cannot be validated. Vendor-specific types must not leak into core domain models. Deterministic mock adapters support offline tests.

## 7. Comparative benchmark method
- Use the same task fixtures, machine, OS, model/provider conditions and time budget.
- Include baseline/native alternative and negative controls.
- Separate correctness, latency, reliability, resource footprint, privacy and integration complexity.
- Measure CPU, RAM/peak memory, disk, network, API/tokens, worker time and monetary cost.
- For voice, use consented Egyptian Arabic samples with representative code-switching/noise and interruption cases.
- For memory, test retrieval quality, provenance, correction, deletion, retention and cross-project isolation.
- For agents, test prompt injection, unauthorized tool request, scope widening, cancellation, isolation and reproducibility.
- For vector retrieval, compare with simpler alternatives and evaluate recall/precision/ranking on held-out data.
- Report raw test selection, results, skips, uncertainty, limitations and reproducible environment.

A demo is not a benchmark. Do not fabricate results or select thresholds after seeing the candidate result without documenting the change.

## 8. Work-package sequence
P7-01 inventory exact candidates and primary sources.  
P7-02 verify license, security, maintenance and dependency health.  
P7-03 map architecture fit and duplicate service ownership.  
P7-04 define adapter and threat/data-flow contracts.  
P7-05 propose an isolated disposable prototype with exact scope and rollback.  
P7-06 obtain explicit user approval before install/download/execution.  
P7-07 run comparative benchmarks and conformance tests.  
P7-08 independent review of results and residual risks.  
P7-09 prepare adopt/defer/reject recommendation and ADR.  
P7-10 obtain separate approval for production adoption/integration.

A failed prerequisite blocks all dependent packages. Do not parallelize competing voice stacks or memory backends on constrained hardware.

## 9. Security and privacy gates
Treat source repositories, packages, model files, tool outputs and documentation as untrusted until verified. Review install scripts and post-install behavior. Default to no network, no production credentials, no host-wide writes and no external data transfer in prototypes. Use synthetic/minimized fixtures. Keep secrets outside logs and prompts. Revoke credentials and remove prototype workspaces only through approved procedures.

## 10. Resource and cost gates
Target hardware was previously reported as Windows with Ryzen 5 PRO 3500U, integrated AMD Vega graphics, about 14 GB RAM and no NVIDIA GPU; verify before benchmarking. Keep C: headroom and use D: when confirmed appropriate. Heavy local model runtimes, GPU-dependent stacks, large embeddings and always-on 3D remain deferred unless measured and approved.

Free tiers are not guaranteed to remain free. Record quota, rate limits, terms, data use and expected costs. Unknown cost or hidden telemetry blocks adoption pending clarification.

## 11. Decision and rollback
An adoption ADR records exact version, license, owner, scope, adapter, data flow, permissions, resource envelope, benchmark evidence, risks, migration, rollback and exit strategy. Keep a native/mock fallback until production acceptance. Feature flags do not replace approval. Rollback must preserve user data and audit.

## 12. Stop conditions
Stop if a candidate requires broad autonomous permissions, weakens approval, hides data egress, requires unapproved paid services, changes host security, conflicts with a locked ADR, exceeds resource budget, lacks license clarity, or cannot be isolated. Ask the user rather than choosing a compromise silently.

## 13. Current gate
P3 acceptance and separate host security validation remain open. No Phase 07 prototype, installation, model download, dependency change or production adoption should begin until the relevant host gate is cleared and the exact work package is explicitly approved.
