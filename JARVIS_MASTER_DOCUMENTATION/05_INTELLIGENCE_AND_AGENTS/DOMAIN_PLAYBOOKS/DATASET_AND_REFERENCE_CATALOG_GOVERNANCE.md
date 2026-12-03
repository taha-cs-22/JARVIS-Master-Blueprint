# Dataset and Reference Catalog Governance — Detailed Specification

**Status:** Approved design. **Implementation authorization:** None.  
**Owner:** Knowledge/Data Governance. **Applies to:** all specialist domains, benchmarks, labs, model evaluation and research.

## 1. Catalog entry contract
Every entry records stable ID; title; creator/provider; canonical source locator; version/release date; retrieval time; checksum/hash; format/schema; license/terms; consent/legal basis; owner; data class; geographic/language scope; collection method; known bias/limitations; permitted purposes; prohibited uses; access scope; retention; derivative relationships; benchmark split; last review; and supersession state.

## 2. Classification
- Public and permissively licensed.
- Public but terms-restricted.
- User-owned/private.
- Consented human-subject data.
- Synthetic/generated.
- Confidential/restricted.
- Security-sensitive/restricted evidence.

Public availability does not mean unrestricted use. Unknown license or provenance defaults to restricted use pending review. Sensitive personal, credential, confidential business and security-incident data require explicit scope and stronger controls.

## 3. Dataset lifecycle
Discover → verify source → inspect license/consent → classify → scan safely → record checksum → validate schema/quality → approve purpose → ingest into isolated catalog → version → use within approved scope → refresh or supersede → archive/delete under policy.

Never execute data files or scripts during ingestion. Untrusted archives and documents are parsed in bounded/sandboxed processes. Preserve originals and record transformations.

## 4. Reference lifecycle
Capture citation metadata and stable locator; verify author/title/date/version; confirm the source actually supports its description; record retrieval date and license; identify authoritative/primary status; link related claims; monitor freshness; mark superseded references. Model-generated citations must be independently resolved before use.

## 5. Evaluation data integrity
Keep training, validation, test and held-out benchmark data separate. Maintain split manifests and hashes. Prevent duplicate/near-duplicate leakage. Restrict evaluator access to hidden labels. Include negative controls, adversarial cases and edge conditions. Version task definitions independently from datasets and model prompts.

## 6. Consent and privacy
Record consent scope, purpose, retention, withdrawal mechanism and permitted transformations. Minimize data and redact identifiers where possible. Do not send personal or restricted datasets to external benchmark/evaluation services without explicit approval. Deletion requests propagate to derivatives and indexes, with backup/processor limitations reported.

## 7. License and intellectual property
Record SPDX identifier where available, attribution, redistribution restrictions, model-training restrictions, commercial-use limits and derivative obligations. A dataset may be viewable but not redistributable or usable for training. Escalate unclear terms rather than assuming permissive use.

## 8. Quality and bias
Validate schema, missingness, duplicates, label quality, temporal coverage, geographic/language representativeness, sampling method and known measurement bias. Document data drift and collection artifacts. Do not claim representativeness without evidence.

## 9. Access and audit
Access is role-, purpose- and project-scoped. Log reads/exports of restricted assets. Benchmark labels and security fixtures receive stricter access. Connector access is revocable. No dataset catalog entry grants tool or agent permission.

## 10. Failure behavior
Unknown license → restrict. Checksum mismatch → quarantine. Consent withdrawn → suspend affected processing and initiate deletion workflow. Split leakage → invalidate benchmark result. Stale reference → flag. Source unavailable → preserve locator and mark unverifiable.

## 11. Acceptance
Complete metadata; license/consent review; checksum and version integrity; split leakage tests; bias/limitations documentation; purpose-bound access; retention/deletion workflow; reference freshness; and reproducible benchmark provenance.
