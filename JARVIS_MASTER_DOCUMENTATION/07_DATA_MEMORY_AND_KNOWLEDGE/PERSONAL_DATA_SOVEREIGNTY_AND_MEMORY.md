# Personal Data Sovereignty and Memory

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

The user owns and controls personal/project data. Provide understandable inventory, purpose, access boundaries, export, correction, retention, deletion, and audit. Minimize collection; no hidden secondary use or undisclosed provider transfer.

Classes: public, project-internal, personal, sensitive personal, credentials/secrets, security-restricted evidence. Each has explicit storage, processing, transfer, retention, and access rules.

Memory layers: authoritative records (decisions/policies/approvals); session context; episodic experience/lessons; derived semantic index; optional external cumulative-memory backend. External memory is never authority.

Hindsight boundary: dedicated adapter/client and deterministic mock first. Real deployment, hosted embeddings/reranking, data egress, and infrastructure require separate review and approval. No competing custom cumulative-memory system. Results advisory only. Project banks isolated by default; cross-project recall requires explicit scope. Redact sensitive data before external processing. Support inspect/export/correct/revoke/forget, including propagation to derived indexes/backups under declared retention.
