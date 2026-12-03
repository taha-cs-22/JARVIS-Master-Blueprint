# Memory, Hindsight & Context Architecture

**Document ID:** JVC-TA-004  
**Status:** Design specification

## 1. Purpose

Define how JARVIS remembers useful experiences without confusing memory with truth, policy or permission. Hindsight is adopted as an advisory memory capability through a dedicated adapter, initially backed by a deterministic mock for repeatable tests. Production storage choices remain open.

## 2. Authority hierarchy

1. Current user instruction and applicable system safety constraints.
2. Identity, policy and authorization services.
3. Approved requirements, current project state and verified source evidence.
4. Operational records and audit history.
5. Retrieved knowledge and memory.
6. Model inference and hypotheses.

Memory can suggest what worked, what failed and what to consider. It cannot override a current instruction, change scope, authorize a tool, suppress an audit event or claim a historical guess is fact.

## 3. Memory classes

- **Episodic memory:** what happened in a specific interaction or mission.
- **Semantic memory:** generalized facts or concepts derived from experiences and sources.
- **Procedural memory:** reusable approaches and workflows, subject to current validation.
- **Preference memory:** stable user preferences that are appropriate to retain.
- **Outcome memory:** whether a plan succeeded, failed or was inconclusive.
- **Lesson memory:** a cautiously generalized lesson with evidence and confidence.
- **Project continuity memory:** decisions, constraints, artifacts and unresolved issues for a project.

Sensitive information requires special handling and may be excluded from memory entirely under policy.

## 4. Memory record contract

A memory record SHOULD contain:
- memory ID and schema version;
- memory type;
- concise content;
- source experience or source references;
- subject/entity references;
- observed timestamp and recorded timestamp;
- confidence and evidence quality;
- sensitivity classification;
- retention/expiry metadata;
- status: candidate, accepted, stale, disputed, superseded or deleted;
- extraction method/model version;
- correction history.

A generated summary must not erase links to the original source or imply stronger certainty than the source supports.

## 5. Hindsight adapter

The Memory Service communicates with Hindsight through an adapter boundary:
- `retain(experience)` — submit a bounded experience record;
- `recall(query, context, filters)` — retrieve relevant memories;
- `reflect(scope)` — propose patterns or lessons;
- `supersede(memory_id, reason)` — mark an earlier lesson as superseded;
- `health()` — report adapter/backend status.

The adapter normalizes vendor-specific formats and enforces classification, size limits and provenance. The application must not depend directly on Hindsight-specific internals.

Initial development mode uses a deterministic mock backend with fixed fixtures, predictable ranking and simulated failures. This permits contract tests without a live database or external dependency.

## 6. Memory write pipeline

1. Capture an eligible experience after an interaction or mission milestone.
2. Remove secrets and disallowed sensitive content.
3. Classify and minimize the record.
4. Separate observed facts from model interpretations.
5. Attach mission, source and audit references.
6. Evaluate whether retention is useful and permitted.
7. Store as a candidate or accepted record according to policy.
8. Emit a memory-retained event and trace.
9. Allow later correction, expiry or supersession.

Do not store every token or every transient thought. Memory should retain durable, useful information rather than indiscriminate conversation dumps.

## 7. Recall pipeline

1. Receive a task-scoped recall request.
2. Check principal access and classification.
3. Rewrite/expand the query only within permitted context.
4. Retrieve candidate memories.
5. Rank by relevance, recency, confidence, provenance and task fit.
6. Detect conflicts, stale records and contradictory outcomes.
7. Return bounded excerpts with citations/references and uncertainty.
8. Log retrieval metadata without leaking protected content.
9. Let the reasoning layer decide whether and how to use the result.

A recall result is not an instruction. It must be presented to reasoning as evidence with a memory label and confidence.

## 8. Context assembly

Context Service assembles a bounded context package from:
- current user turn and active conversation;
- relevant session history;
- current project/mission state;
- verified source evidence;
- relevant memory;
- active constraints and preferences;
- tool/model capability metadata.

Each context item includes source type, authority level, timestamp, relevance and classification. Context is token-budgeted; higher-authority and directly relevant material takes precedence over old or weakly related memories.

## 9. Conflict handling

If memory conflicts with a current user instruction, current instruction wins unless a higher-level safety or authorization rule applies. If two memories conflict, preserve both provenance records, mark the conflict and prefer neither automatically without evidence. If a memory conflicts with current project artifacts, current verified artifacts take precedence and the memory is marked stale or disputed.

## 10. Privacy and retention

- Provide configurable memory categories and retention.
- Support user inspection and correction through an appropriate interface.
- Do not expose one principal's private memory to another.
- Do not send restricted memories to hosted models.
- Apply deletion/retention rules across derived indexes and caches.
- Audit administrative memory operations without copying sensitive content into logs.

## 11. Failure behavior

If memory is unavailable, core task execution may continue where policy permits; it must not invent recalled context. If a recall timeout occurs, proceed without memory or ask for context when materially necessary. If retention fails, report the failure without falsely claiming that the experience was saved.

## 12. Acceptance criteria

- Mock backend produces deterministic results.
- No memory result can grant a capability or approval.
- Every recalled item exposes provenance and confidence.
- Conflicts are surfaced rather than silently merged.
- Sensitive content is filtered before retention and provider routing.
- Memory outage does not corrupt mission state.
