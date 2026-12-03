# Knowledge Graph and Retrieval Architecture

**Status:** APPROVED DESIGN. **Provenance:** Newly authored. **Implementation authorization:** None.

## Graph model
Nodes represent people (only when necessary and consented), projects, capabilities, agents, tools, providers, missions, artifacts, evidence, claims, concepts, devices, and decisions. Edges are typed, directional where meaningful, time-bounded, provenance-linked, and access-controlled.

## Retrieval pipeline
Normalize query → classify purpose/sensitivity → resolve entities → enforce access filters before ranking → retrieve lexical/structured/vector candidates → freshness and provenance weighting → contradiction detection → assemble evidence-linked response → log access metadata.

## Trust rules
Retrieval relevance is not truth. A high similarity score does not verify a claim. Every factual claim should retain source pointers, timestamps, confidence, and verification status. External pages and tool outputs remain untrusted.

## Index policy
Vector indexes are optional derived acceleration. Start with deterministic lexical/relational retrieval where adequate. Adopt Qdrant or another vector store only after benchmark proves retrieval benefit and resource fit. Indexes must be rebuildable and support deletion/retention propagation.

## Evaluation
Measure recall@k, precision@k, source coverage, stale retrieval rate, contradiction detection, access-filter leakage, latency, and memory/storage footprint.
