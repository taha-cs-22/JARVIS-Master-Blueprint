# JARVIS Memory & Knowledge Architecture

**Document ID:** JARVIS-MEM-001\
**Version:** 1.0\
**Status:** Proposed architecture; Hindsight remains the selected
direction subject to integration validation\
**Date:** 2026-12-02\
**Depends on:** Runtime Architecture; Governance Standard; Component
Adoption Strategy

## 1. Purpose

Provide continuity and useful learning while preserving user control,
provenance, correction, privacy, and strict separation between memory
and authority.

## 2. Memory domains

Separate stores or logical namespaces should distinguish:
- **Conversation history:** user/assistant turns and session metadata.
- **Episodic memory:** events, experiences, outcomes, and lessons.
- **Semantic knowledge:** durable facts, concepts, and relationships.
- **Procedural knowledge:** validated workflows and skills.
- **Project memory:** requirements, decisions, artifacts, dependencies,
  and status.
- **Preference memory:** user-approved interaction and presentation
  preferences.
- **Operational telemetry:** traces and metrics, subject to retention
  controls.

These domains may share infrastructure, but must retain distinct
schemas, access rules, and lifecycle policies.

## 3. Hindsight integration

Hindsight is the selected long-term memory direction. Integrate it
through a JARVIS-owned adapter:
- `retain(experience, provenance, scope)`
- `recall(query, scope, filters)`
- `reflect(context, scope)`
- `correct(memory_id, correction)`
- `forget_or_supersede(memory_id, reason)` where supported by the
  backend's governance and deletion contract.

Use a deterministic mock backend for tests. The adapter should prevent
vendor-specific concepts from leaking into core domain logic.

## 4. Authority boundary

Memory is advisory only:
- it cannot grant tool permissions;
- it cannot approve requirements or work packages;
- it cannot change policy;
- it cannot override current user instructions;
- it cannot authorize external side effects;
- it cannot convert an inferred preference into consent.

Policy, identity, approval, and audit services remain authoritative.

## 5. Memory record schema

Recommended fields:
- memory ID and domain;
- content or structured representation;
- source and provenance;
- created/observed timestamps;
- confidence and verification status;
- sensitivity and data classification;
- owner and access scope;
- related entities and project references;
- validity interval or expiry;
- version and supersession links;
- correction history;
- retention and deletion policy.

## 6. Retrieval pipeline

1. Classify the current task and data sensitivity.
2. Determine permitted memory scopes.
3. Retrieve candidate memories.
4. Rank by relevance, recency, confidence, and provenance.
5. Detect contradictions and stale information.
6. Present uncertainty where evidence is weak.
7. Ground important claims in current primary sources.
8. Record retrieval provenance in the trace.

Do not inject every memory into every prompt. Use minimal relevant
context.

## 7. Write pipeline

A candidate memory should be checked for:
- source quality;
- duplication;
- sensitivity;
- user intent and retention basis;
- confidence;
- contradiction with existing records;
- scope and ownership.

Important facts should not be silently promoted from unverified model
inference to verified knowledge.

## 8. Correction and lifecycle

Support:
- user correction;
- supersession by newer evidence;
- expiry of temporary facts;
- project archival;
- export and inspection;
- retention review;
- deletion where legally and technically supported.

A correction should preserve an audit trail without continuing to
surface the incorrect fact as current.

## 9. Knowledge graph

The Universal Knowledge Graph should model entities and typed
relationships with provenance. It is a shared knowledge projection, not
an independent source of authority. Entity merges and relationship
changes need confidence thresholds, reversible history, and review for
high-impact cases.

## 10. Security and privacy

- Enforce per-domain access control.
- Apply sensitivity labels.
- Minimize retention of raw audio and secrets.
- Avoid embedding credentials or authentication tokens.
- Respect local-first data boundaries.
- Require explicit policy and approval before externalizing sensitive
  content.
- Isolate agent memory scopes.
- Audit reads and writes for sensitive namespaces.

## 11. Evaluation

Measure:
- retrieval precision and recall;
- factual grounding;
- stale-memory rate;
- contradiction detection;
- correction effectiveness;
- unauthorized memory access;
- latency and resource use;
- user-rated usefulness;
- privacy leakage.

## 12. Acceptance criteria

- Hindsight is accessed only through the adapter.
- Mock and real backend share contract tests.
- Memory cannot authorize actions.
- Every retrieved item has provenance.
- Corrections and supersession work.
- Access scopes are enforced.
- Sensitive data is excluded or protected according to policy.
- Retrieval failures degrade safely without inventing memories.
