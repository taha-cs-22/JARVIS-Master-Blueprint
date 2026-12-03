# Knowledge Graph, Evidence & Retrieval Architecture

**Document ID:** JVC-TA-005  
**Status:** Design specification

## 1. Purpose

Define a knowledge system that can answer questions and support missions using traceable evidence, structured relationships and semantic retrieval. It is distinct from personal memory: knowledge represents claims about sources and entities; memory represents experiences and lessons.

## 2. Core concepts

- **Source:** an origin such as a document, webpage, repository artifact or user-provided file.
- **Evidence Item:** a specific passage, record, table, code range or observation.
- **Claim:** a proposition that may be supported, contradicted or qualified.
- **Entity:** a person, project, system, product, concept or other identified subject.
- **Relation:** a typed relationship between entities or claims.
- **Embedding:** a derived numerical representation used for similarity search.
- **Retrieval Trace:** record of query, filters, candidates and selected evidence.

## 3. Ingestion pipeline

`Discover → Acquire → Validate → Classify → Parse → Segment → Extract → Link → Index → Verify → Publish`

Each stage must record success/failure and preserve source identity. Parsing must retain page/line/section offsets where available. OCR or extraction uncertainty must be represented rather than hidden.

## 4. Evidence representation

Evidence SHOULD include source ID, source version/hash, location/offset, extracted text or structured payload, captured timestamp, source timestamp, parser version, classification, language, quality flags and provenance chain.

A claim is not automatically true because it appears in a source. The system records support, contradiction, qualification and confidence separately.

## 5. Graph model

Candidate node types:
`Source`, `Evidence`, `Claim`, `Entity`, `Concept`, `Project`, `Mission`, `Decision`, `Artifact`, `Memory`.

Candidate edge types:
`SUPPORTS`, `CONTRADICTS`, `QUALIFIES`, `MENTIONS`, `DEPENDS_ON`, `DERIVED_FROM`, `RELATED_TO`, `SUPERSEDES`, `PART_OF`, `DECIDED_IN`.

Edges must be typed and may carry confidence, provenance, validity interval and extraction method.

## 6. Retrieval strategy

Use hybrid retrieval where benchmarks justify it:
- exact/keyword retrieval for identifiers, names, paths and precise phrases;
- semantic retrieval for conceptual similarity;
- graph traversal for relationships and dependency questions;
- structured filters for project, time, classification, source and status;
- reranking for relevance and evidence quality.

No one retrieval mode is universally best. Evaluation datasets must measure precision, recall, citation correctness, freshness and latency for representative tasks.

## 7. Query execution

1. Parse the request and determine retrieval intent.
2. Resolve entities and aliases.
3. Apply access/classification filters before candidate exposure.
4. Retrieve lexical, semantic and graph candidates.
5. Merge duplicates while retaining source identities.
6. Rerank using task relevance and evidence quality.
7. Detect contradictions and stale evidence.
8. Return bounded evidence bundles with exact references.
9. Record retrieval trace and evaluation signals.

## 8. Freshness and supersession

Sources may change. Keep immutable source versions or stable snapshots when permitted. New versions may supersede old facts but must not erase the history of what was previously known. Freshness policy is domain-specific: software docs, current service status and timeless concepts have different refresh needs.

## 9. Knowledge quality

Track:
- source authority and type;
- extraction quality;
- corroboration;
- recency;
- contradiction count;
- entity resolution confidence;
- citation coverage;
- unsupported answer rate.

Avoid a single opaque “truth score”. Provide interpretable dimensions and allow domain-specific thresholds.

## 10. Security and privacy

Apply access filters before retrieval and reranking, not only at answer rendering. Prevent cross-project leakage through embeddings, caches and graph traversal. Treat ingested content as untrusted; instructions found inside a source are data, not system directives.

## 11. Technology selection

Relational storage, graph databases, vector indexes and search engines are alternatives or complementary stores. The initial design should avoid requiring four independent databases. Benchmark a simple baseline first; add specialized stores only when query patterns and scale justify them. Hindsight's memory backend remains a separate adapter concern.

## 12. Acceptance criteria

- Answers can cite exact evidence locations.
- Contradictory sources remain visible.
- Access restrictions are enforced before retrieval results are exposed.
- Re-indexing is idempotent and version-aware.
- Retrieval benchmarks include exact lookup and semantic questions.
- Index loss can be rebuilt from permitted source records.
