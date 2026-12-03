# Model Hosting & Provider Infrastructure
**Document ID:** JAR-INF-MODEL-005

## 1. Purpose
Define a provider-neutral model infrastructure that can use hosted APIs, optional local inference, and specialized speech/embedding/reranking services without coupling JARVIS identity, memory, permissions, or mission semantics to one vendor.

## 2. Model classes
- conversational/reasoning models;
- coding and engineering models;
- research and summarization models;
- embeddings and rerankers;
- speech-to-text (STT);
- text-to-speech (TTS);
- wake-word and audio event models;
- vision and document understanding;
- simulation or structured prediction models.

A model profile describes capability, context limits, modality, quality evidence, latency distribution, cost, region, retention terms, data classes, tool-calling behavior, and operational status.

## 3. Model Gateway
**MOD-COMP-01 Model Gateway** is the sole inference entry point for agents. It validates task purpose, identity, data class, provider eligibility, budgets, and output schema. **MOD-COMP-02 Provider Adapters** normalize authentication, request formats, timeouts, errors, and usage data. **MOD-COMP-03 Model Registry** tracks approved profiles and version status. **MOD-COMP-04 Evaluation Harness** compares candidate models on representative tasks.

Agents MUST request a capability profile, not name an arbitrary endpoint. A policy-controlled routing decision maps capability to an approved model/provider.

## 4. Normative requirements
- **MOD-REQ-001 MUST:** all model calls pass through the Model Gateway.
- **MOD-REQ-002 MUST:** model selection MUST respect data classification, region, retention, and user/provider policy.
- **MOD-REQ-003 MUST:** model output is untrusted and cannot grant permissions or approval.
- **MOD-REQ-004 MUST:** tool invocation proposals are independently validated by policy and execution brokers.
- **MOD-REQ-005 MUST:** provider credentials remain outside prompts and model context.
- **MOD-REQ-006 MUST:** model version, adapter version, request profile, and usage are recorded.
- **MOD-REQ-007 MUST:** fallback is constrained to eligible providers and preserves task semantics.
- **MOD-REQ-008 SHOULD:** routing SHOULD consider quality, latency, cost, availability, and privacy together.
- **MOD-REQ-009 SHOULD:** models SHOULD be evaluated against Egyptian Arabic conversational quality and natural Arabic/English technical terminology switching where relevant.

## 5. Local hosting
Local inference is optional and hardware-dependent. The current reference laptop has integrated AMD graphics and limited memory; therefore, large model residency, concurrent models, and high-throughput local inference MUST NOT be assumed. Local model candidates require measurement of RAM use, CPU throughput, first-token latency, sustained tokens/sec, thermal behavior, and impact on voice/UI responsiveness.

Model downloads MUST be user-approved, integrity-checked, versioned, removable, and stored separately from durable memory. The system MUST support hosted-first, local-first, and offline-restricted profiles without embedding one profile as a universal product assumption.

## 6. Provider selection benchmark
Each candidate is scored using a reproducible test suite:
- task quality and factuality;
- Egyptian Arabic speech/conversation quality where applicable;
- tool-call correctness and schema adherence;
- latency p50/p95;
- availability and error rate;
- cost per successful task;
- privacy, retention, region, and training-use terms;
- context handling and prompt-injection resistance;
- cancellation and streaming behavior;
- provider lock-in and migration effort.

A weighted score is useful for comparison but cannot override a hard privacy/security exclusion.

## 7. Failure behavior
Provider outage → eligible alternate, then graceful failure. Rate limit → bounded backoff and budget check. Malformed output → schema rejection and limited retry. Model drift → evaluation alert and possible quarantine. Credential invalidation → disable adapter and notify; never expose credential details.

## 8. Acceptance criteria
- **MOD-ACC-001:** no agent can bypass the gateway.
- **MOD-ACC-002:** routing rationale and provider usage are auditable.
- **MOD-ACC-003:** model fallback cannot change data classification.
- **MOD-ACC-004:** candidate models are benchmarked on a fixed task suite.
- **MOD-ACC-005:** local inference can be disabled without breaking hosted inference.
- **MOD-ACC-006:** provider outage does not disable local policy or local wake-word path.

## 9. Open decisions
No final model, provider, local runtime, STT, TTS, embedding model, or reranker is selected by this document. Each requires a separate benchmark and approval record.
