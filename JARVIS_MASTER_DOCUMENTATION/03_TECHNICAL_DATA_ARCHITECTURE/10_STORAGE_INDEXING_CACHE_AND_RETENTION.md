# Storage, Indexing, Cache and Retention

**Status:** APPROVED DESIGN; concrete technology not selected. **Implementation authorization:** None.

## Storage tiers
Transactional authoritative store; append-only audit/evidence store; artifact/object store; rebuildable search/vector indexes; ephemeral cache; encrypted credential store. Avoid a single catch-all database with unclear authority.

## Data rules
Define schema owner, backup policy, encryption, access control, retention, deletion, export, migration, and integrity checks per tier. Credentials never enter application databases as plaintext. Derived indexes must carry source IDs and deletion lineage.

## Caching
Cache only data with known sensitivity and freshness. Include scope in cache keys; invalidate on permission revocation, deletion, version change, and expiry. Never serve cached privileged data across users/devices.

## Retention
Purpose-based schedules; legal/security holds only through explicit governance; user-visible export and deletion; deletion propagation to replicas/indexes/backups according to declared backup lifecycle. Do not silently retain expired personal data.

## Technology decision
PostgreSQL, SQLite, Qdrant, and object storage remain candidates selected per measured requirements. Avoid premature multi-database deployment on constrained hardware.
