# CAP-019 — Evidence and Truth Provenance

**Status:** Approved design scope. **Implementation authorization:** None.  
**Owner:** Knowledge Integrity with Governance/Audit. **Criticality:** Foundational.

## Mission
Preserve where every material claim, decision, recommendation, and artifact came from, how it was transformed, when it was observed, how it was checked, and what uncertainty remains. JARVIS must distinguish evidence from interpretation, memory from source, and integrity from truth.

## Evidence record
Each evidence object has a stable ID; source identity and locator; capture method; observed/recorded/ingested timestamps; timezone; content hash and algorithm; media/type; actor/tool and version; scope/context; license/usage constraints; data classification; chain-of-custody events; redactions; retention; related entities and claims; verification method/result; confidence rationale; and version lineage.

## Claim model
A claim is separately represented with text/proposition, scope, subject, predicate, time interval, source evidence links, support/refutation/qualification relations, confidence, verification status, author/agent, assumptions, and last-reviewed time. One source may support only part of a claim. Contradictory evidence remains linked rather than being silently averaged away.

## Provenance graph
Represent source → capture → extraction → transformation → derived artifact → claim → analysis → decision → action → outcome. Each edge records operation, actor, tool/model/version, time, parameters where safe, and integrity reference. Raw evidence is immutable by policy; derived interpretations are versioned and can be corrected without rewriting the original.

## Verification states
Unreviewed, source-checked, independently corroborated, partially supported, disputed, contradicted, stale, unverifiable, and withdrawn. Confidence is not the same as verification. A hash match proves byte integrity only; it does not prove source authenticity or factual correctness. Model-generated content is not primary evidence unless independently grounded.

## Ingestion and handling
Capture original bytes/metadata where lawful and permitted; calculate hash; classify sensitivity/license; record source and method; scan safely; preserve chain of custody; extract text/metadata into linked derivatives; validate extraction; and record tool/model versions. Never execute untrusted content merely to inspect it. If parsing changes content, preserve original and transformation record.

## Decision support
Recommendations must expose key supporting and opposing evidence, source freshness, assumptions, confidence, and unresolved gaps. Critical decisions require independent corroboration appropriate to consequence. Conflicting sources are represented as competing hypotheses and resolved only with an explicit rationale.

## Interfaces
Integrates with Universal Knowledge Graph, Knowledge Verification Engine, Memory, Decision Intelligence, Temporal Intelligence, audit ledger, data sovereignty, file/connector ingestion, and report export. It provides evidence references; it does not itself grant permissions or authorize action.

## Failure behavior
Hash mismatch → quarantine and integrity incident. Missing locator → mark unverifiable. Chain-of-custody gap → disclose. Stale source → flag freshness. Conflicting claims → preserve both and request review when material. Restricted license → block prohibited reuse. Evidence service unavailable → do not present unsupported claim as verified.

## Acceptance
Reproducible lineage from source to decision; immutable originals; hash checks; explicit transformation records; claim-level support/refutation; freshness handling; license enforcement; redaction audit; and independent reviewer can reconstruct why a recommendation was made.
