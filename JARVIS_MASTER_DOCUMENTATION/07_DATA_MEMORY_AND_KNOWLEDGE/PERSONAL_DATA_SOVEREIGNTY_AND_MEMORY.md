# Personal Data Sovereignty and Memory Architecture

**Status:** APPROVED DESIGN  
**Provenance:** Newly authored integration of memory and data ownership decisions.  
**Implementation authorization:** None.

## Sovereignty principles
The user owns and controls personal/project data. JARVIS must provide understandable data inventory, purpose limitation, access boundaries, export, correction, retention, deletion, and audit. Data minimization is default. No hidden secondary use or undisclosed provider transfer.

## Data classes
Public; project-internal; personal; sensitive personal; credentials/secrets; security-restricted evidence. Each class has allowed storage, processing, transfer, retention, and access rules. Secrets and restricted evidence are excluded from ordinary memory and documentation.

## Memory layers
- **Authoritative records:** decisions, approved preferences, project state, approvals, policies, and durable facts.
- **Session context:** temporary conversation/task state.
- **Episodic memory:** meaningful experiences, outcomes, mistakes, and lessons.
- **Semantic/knowledge index:** derived searchable representations with source links.
- **External cumulative-memory backend:** adapter-isolated and optional; never authority.

## Hindsight integration boundary
Use a dedicated adapter/client and deterministic mock backend first. Real deployment, hosted embeddings/reranking, external data egress, and infrastructure require separate review and explicit approval. No duplicate custom cumulative-memory system. Hindsight results remain advisory; current verified records and control-plane policy take precedence.

## User controls
Inspect what is retained, why, where, and for how long; export in portable formats; correct stale records; revoke device/provider access; request forgetting/deletion with dependency-aware handling; review deletion evidence. Deletion must propagate to derived indexes and backups according to declared retention policy.

## Isolation
Project banks are isolated by default. Cross-project recall requires explicit scope and policy. Sensitive content is redacted before external processing. Stable opaque IDs are preferred over raw identifiers.
