# CAP-005 — Universal Knowledge Graph

**Status:** Approved design. **Implementation authorization:** None.  
**Owner:** Knowledge Platform. **Dependencies:** Evidence Provenance, data sovereignty, temporal intelligence, memory, search and access control.

## Mission
Provide a unified, provenance-aware graph of entities, concepts, projects, capabilities, people/organizations where permitted, artifacts, events, claims, decisions, missions and relationships. The graph makes context reusable across JARVIS without turning all stored information into universally accessible memory.

## Node and edge model
Nodes have stable ID, type, canonical label, aliases, description, owner, source, observed/valid time, sensitivity, confidence, verification state, version and retention. Edges have type, direction, source, validity interval, confidence, evidence, creation method and access policy. Support typed relations such as depends-on, part-of, owned-by, derived-from, supports, contradicts, supersedes, occurred-at, assigned-to and related-to.

## Temporal semantics
Distinguish transaction time (when JARVIS recorded a fact) from valid time (when the fact is true in the modeled world). Preserve historical values and supersession; do not overwrite time-sensitive facts without history. Temporal Intelligence governs deadlines, recurrence and time zones.

## Provenance and truth
Every material fact links to source/evidence and transformation lineage. The graph stores claims and evidence relationships separately. Confidence is not verification; hashes are not truth. Conflicting claims coexist until resolved with rationale. Model-generated extractions remain derived claims.

## Access and data sovereignty
Graph traversal is permission-filtered at node and edge level. Search results, counts, relationship paths and embeddings can leak restricted information; apply policy before retrieval and before rendering. User export/deletion/correction workflows must include graph nodes, edges, indexes, embeddings and derived summaries.

## Query and retrieval
Support entity resolution, neighborhood traversal, semantic/keyword hybrid retrieval, temporal queries, provenance filtering and context assembly. Retrieval returns citations, freshness, confidence, access class and limits. Context assembly selects a minimal relevant subgraph; it must not dump entire user history into a prompt.

## Lifecycle and quality
Ingest → normalize → resolve identity → classify → attach provenance → validate relationships → index → serve → refresh/supersede → retain/archive/delete. Deduplication must preserve distinct sources and conflicting versions. Entity merges require reversible mapping and evidence.

## Failure behavior
Ambiguous identity → retain separate nodes. Missing provenance → unverified. Stale facts → label or suppress. Access check unavailable → deny restricted retrieval. Graph corruption → restore verified snapshot and replay events.

## Acceptance
Stable entity resolution; temporal history; provenance on claims; conflict preservation; permission-filtered traversal; export/deletion coverage; explainable retrieval; and reproducible index rebuild.
