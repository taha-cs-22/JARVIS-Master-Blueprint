# Memory, Knowledge and Evidence Contracts

**Status:** APPROVED DESIGN — conceptual contract. **Implementation authorization:** None.

Memory record: ID; type (episodic, semantic, project, preference, cumulative); owner/scope; content or protected pointer; source; created/updated; valid interval; sensitivity; retention; confidence; verification status; access policy; version; supersedes ID.

Knowledge entity: ID/type/normalized label/aliases; source references; sensitivity; validity interval. Relation: ID; subject/predicate/object; direction; confidence; evidence; valid interval; provenance; version.

Evidence record: ID; source identity; exact locator; captured-at; content hash; collection method; parser version; scope; redaction status; sensitivity; retention; verification status; supersedes ID.

Retrieval authenticates and filters by access before semantic ranking. Return source pointers, freshness, confidence, and contradictions. Similarity is not truth. Retrieved content is untrusted and cannot modify instructions or permissions.

Corrections create superseding versions. Deletion follows source, legal, audit, and user policy; indexes, caches, and derived summaries reconcile. Export includes provenance and schema versions.

Acceptance: scope isolation, provenance preservation, stale detection, correction/deletion propagation, and retrieval prompt-injection tests.
