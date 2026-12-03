# Storage & Database Deployment Architecture
**Document ID:** JAR-INF-STORAGE-008

## 1. Purpose
Specify storage domains and deployment boundaries for operational state, memory, knowledge, events, audit, artifacts, indexes, and caches without prematurely choosing a database product.

## 2. Data domains
- **STR-DOM-01 Identity & Configuration:** stable identities, profiles, settings, versioned configuration.
- **STR-DOM-02 Mission & Operations:** mission state, task dependencies, checkpoints, execution outcomes.
- **STR-DOM-03 Memory:** Hindsight experience records and retrieval metadata; advisory only.
- **STR-DOM-04 Knowledge:** source documents, extracted facts, provenance, embeddings, indexes.
- **STR-DOM-05 Event Journal:** ordered domain events and replay metadata.
- **STR-DOM-06 Audit Ledger:** protected security and authorization evidence.
- **STR-DOM-07 Artifacts:** generated files, reports, simulations, media, build outputs.
- **STR-DOM-08 Cache:** reconstructible temporary data with bounded retention.

These domains may share a physical database initially only if logical access controls, retention, backup, and migration boundaries remain enforceable.

## 3. Storage architecture
Use repository interfaces and schema ownership. Services access their own data through approved APIs; cross-domain queries use explicit read models or governed query services. The city and dashboards consume read models and must not write operational state directly.

## 4. Normative requirements
- **STR-REQ-001 MUST:** authoritative mission, policy, approval, and audit state MUST be distinguishable from advisory memory.
- **STR-REQ-002 MUST:** each data domain MUST declare owner, schema version, sensitivity, retention, backup, and deletion rules.
- **STR-REQ-003 MUST:** writes that affect mission state MUST be transactional or use a documented consistency protocol.
- **STR-REQ-004 MUST:** event processing MUST be idempotent or detect duplicates.
- **STR-REQ-005 MUST:** caches MUST be reconstructible and bounded.
- **STR-REQ-006 MUST:** backup restore MUST preserve audit chain integrity or explicitly flag a gap.
- **STR-REQ-007 MUST:** migrations MUST be versioned, tested, and recoverable.
- **STR-REQ-008 SHOULD:** storage adapters SHOULD permit replacing database, vector store, and event infrastructure independently.

## 5. Candidate technology categories
Relational database for transactional entities; document/object storage for artifacts; vector index for semantic retrieval; append-only event journal for replay; queue or event bus for asynchronous delivery; local file cache for transient assets. Candidates and combinations require benchmark. Do not assume PostgreSQL, SQLite, Qdrant, Redis, NATS, Kafka, or any other named technology is selected.

## 6. Consistency and event delivery
The architecture should prefer transactional outbox/inbox patterns or an equivalent reliable handoff where state changes and event publication must remain consistent. Consumers track event IDs and schema versions. Ordering guarantees are declared per aggregate; global total ordering is not assumed unless required and proven.

## 7. Backup, retention, and migration
Backup policy is domain-specific. Audit, mission state, user-created artifacts, and memory have different retention needs. Model caches and temporary render assets may be disposable. Restore procedures must be tested, not merely documented. Migration plans include preflight checks, backup, schema transformation, validation, rollback criteria, and post-migration reconciliation.

## 8. Failure modes
Database unavailable: reject writes requiring durability; do not acknowledge success. Vector index unavailable: use lexical or metadata fallback if available and mark retrieval degraded. Event bus unavailable: persist to durable outbox and retry within limits. Disk full: preserve critical writes through reserved space or fail safely; never silently discard audit. Corrupt index: rebuild from source records. Corrupt source record: quarantine and report.

## 9. Security and observability
Encrypt sensitive data at rest where supported, protect key material, enforce per-domain access, log administrative reads/writes, and redact payloads. Metrics: database latency, lock contention, pool saturation, queue/outbox lag, index freshness, disk growth, backup age, restore verification, migration duration.

## 10. Acceptance criteria
- **STR-ACC-001:** authoritative and advisory records are separated by schema/API and access rules.
- **STR-ACC-002:** migrations pass upgrade, rollback, and recovery tests.
- **STR-ACC-003:** backup restore meets defined RPO/RTO per domain.
- **STR-ACC-004:** event replay does not duplicate non-idempotent side effects.
- **STR-ACC-005:** city/dashboard projections cannot mutate operational truth.
- **STR-ACC-006:** index loss does not destroy source knowledge.

## 11. Open decisions
Database, vector store, queue/event bus, object storage, encryption provider, and schema migration tools are TBD. Benchmark representative read/write patterns, concurrent workers, laptop resource cost, recovery, portability, and operational complexity.
