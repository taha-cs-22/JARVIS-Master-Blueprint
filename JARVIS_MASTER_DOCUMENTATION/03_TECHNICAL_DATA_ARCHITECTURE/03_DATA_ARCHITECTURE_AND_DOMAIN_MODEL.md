# Data Architecture and Domain Model

**Status:** APPROVED DESIGN. **Provenance:** Newly authored. **Implementation authorization:** None.

## Core entities
User, Device, Session, Conversation, Message, Decision, Approval, PolicySnapshot, Capability, Agent, Tool, ProviderProfile, Mission, WorkPackage, Execution, Event, Artifact, Evidence, Claim, Entity, Relationship, MemoryRecord, ResourceSample, Incident, VersionBranch.

## Common metadata
Every durable record should include stable ID, schema version, created/updated timestamps, actor, source/provenance, sensitivity, access policy, lifecycle state, and correlation/causation IDs where relevant. Evidence-bearing records additionally include content hash, capture method, and verification status.

## Authority classes
- Authoritative: policy, approval, mission state, identity, audit, user decisions.
- Operational: task/execution state and runtime health.
- Derived: embeddings, summaries, graph projections, dashboards, visual city state.
- External: provider responses and imported content, always untrusted until validated.

## Relationships
Mission contains work packages; work packages depend on artifacts and may create executions; executions emit events and outputs; approvals bind to exact mission/work package/action scope; evidence supports claims; claims refer to entities and time intervals; memory records point to experiences and evidence; branches reference parent versions.

## Data integrity
Use foreign keys or equivalent invariants, explicit state machines, idempotency keys, optimistic concurrency, schema migration records, and transactional audit correlation. Avoid silent destructive migrations. Derived indexes must be rebuildable from authoritative records.
