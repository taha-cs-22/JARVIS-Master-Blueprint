# Model Gateway & Provider Routing Architecture

**Document ID:** JVC-TA-007  
**Status:** Design specification

## 1. Purpose

Provide one governed interface for language models, embeddings, rerankers and future multimodal capabilities. The gateway abstracts provider differences while preserving privacy, cost, quality, latency and capability constraints.

## 2. Responsibilities

- provider and model registry;
- capability metadata and version tracking;
- request normalization and response normalization;
- policy-aware model eligibility;
- routing and fallback;
- token/cost/latency accounting;
- timeout, retry and rate-limit handling;
- streaming and cancellation;
- prompt/template version references;
- model evaluation and health;
- secret reference resolution without exposing credentials.

## 3. Routing inputs

A routing decision may consider:
- task type and required capabilities;
- quality threshold and evaluation history;
- data classification and allowed processing location;
- user preference and approved provider list;
- latency target;
- estimated token and monetary cost;
- context length;
- tool-use support;
- model availability and rate limits;
- resource constraints;
- fallback policy.

The router must not select a provider that violates data policy merely because it is cheaper or faster.

## 4. Request contract

A model request includes request ID, task/mission reference, principal, agent, task class, model capability requirements, prompt/input references, classification, maximum output, deadline, budget, streaming preference, tool policy and trace IDs.

The gateway returns normalized output, provider/model/version, usage, latency, finish reason, safety metadata where available, and error/retry information.

## 5. Provider profiles

Support conceptual profiles:
- hosted API models;
- local model servers;
- embedding models;
- rerankers;
- speech models via separate audio interfaces;
- vision/multimodal models.

No provider or model is permanently selected by this document. The user's current OpenCode workflow uses DeepSeek V4.1 Flash Free; this is an existing development preference, not a mandate for JARVIS production routing and must not be changed by an agent without explicit instruction.

## 6. Routing policy

Suggested routing classes:
- interactive conversation: latency-sensitive;
- research synthesis: evidence/quality-sensitive;
- coding: tool and code reasoning capability;
- classification/extraction: low-cost structured output;
- private/restricted processing: approved local-only profile;
- high-risk decision support: independent verification and human review.

For important outputs, use evaluation or a second independent review where justified; do not assume multiple models automatically create truth.

## 7. Retry and fallback

Retry only transient errors, within request budget and deadline. Do not retry invalid requests, policy denials or unsafe tool calls as if they were transient. Fallback must preserve data classification and task capability requirements. A fallback to a weaker model must be disclosed when it materially affects reliability.

## 8. Prompt and tool isolation

System/developer policy is not assembled from untrusted retrieved text. Tool schemas are explicit and validated. Model-generated tool arguments are proposals; Tool Broker revalidates identity, policy, approval and input schema before execution.

## 9. Cost controls

Track estimated and actual usage by mission, agent, model, provider and task class. Enforce per-request and per-mission budgets. Alert before budget exhaustion. Do not silently exceed budget or create paid usage without the relevant approval.

## 10. Evaluation

Maintain representative test sets for:
- instruction following;
- Egyptian Arabic conversational quality;
- tool argument validity;
- factuality and citation accuracy;
- coding task performance;
- latency and cost;
- refusal and boundary behavior;
- robustness to prompt injection;
- privacy leakage.

## 11. Acceptance criteria

- Provider-specific APIs are hidden behind a stable contract.
- Restricted data cannot route to ineligible providers.
- Cost and latency are attributed to the originating mission.
- Retry/fallback is bounded and traceable.
- A provider outage does not corrupt mission state.
- Model choice remains a recorded, reversible decision.
