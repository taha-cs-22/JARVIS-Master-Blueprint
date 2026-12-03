# JVC-01 Intelligence District — Building Capability Blueprints

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

## B-01-01 Reasoning Quarter
**Owner:** Intelligence Orchestrator. Intent resolution, clarification, constraint extraction, plan synthesis, decomposition. Inputs: user utterance and scoped context. Outputs: IntentRecord, Proposal, MissionDraft. No direct tool execution; consequential ambiguity requires clarification. Acceptance: mixed-language intent, ambiguity, correction.

## B-01-02 Research Library
**Owner:** Research Service. Query planning, source catalog, retrieval, deduplication, freshness, research briefs. Inputs: query, allowed domains, access policy. Outputs: SourceRecord, ResearchBrief, coverage gaps. External sources untrusted; egress policy-controlled. Acceptance: attribution, duplicate and stale source handling.

## B-01-03 Knowledge Conservatory
**Owner:** Knowledge Graph Service. Entity resolution, relation typing, graph query, temporal edges, versioning. Inputs: verified records/provenance. Outputs: graph snapshots/query results. Graph is not source-document or permission authority. Acceptance: conflict preservation, temporal validity, access filtering.

## B-01-04 Verification Observatory
**Owner:** Knowledge Verification Engine. Atomic claims, evidence comparison, source independence, contradiction/freshness analysis. Inputs: claims, sources, policy. Outputs: verification assessments with uncertainty. Model confidence is not verification. Acceptance: fabricated citation, syndicated duplicate, contradiction, stale claim tests.

## B-01-05 Decision Studio
**Owner:** Decision Intelligence. Criteria, alternatives, sensitivity, value-of-information, decision log. Inputs: evidence, constraints, objectives. Outputs: DecisionBrief and recommendation. Human decides; consequential domains require stricter review. Acceptance: transparent weights, counterarguments, no false precision.

## B-01-06 Model Exchange
**Owner:** Model Gateway. Capability matching, provider selection, cost/latency, normalization, fallback. Inputs: task type, data class, policy, budget. Outputs: ModelRoute and normalized response. Provider cannot authorize tools; fallback cannot widen disclosure. Acceptance: outage, cost cap, privacy route, normalization.
