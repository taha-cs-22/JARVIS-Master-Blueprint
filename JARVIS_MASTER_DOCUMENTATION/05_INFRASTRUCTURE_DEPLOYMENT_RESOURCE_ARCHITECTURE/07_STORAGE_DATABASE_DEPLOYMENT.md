# Storage and Database Deployment

**Status:** APPROVED DESIGN; database choice open. **Implementation authorization:** None.

Separate transactional records, audit/evidence, artifacts, derived indexes, ephemeral caches, and credentials. SQLite may suit single-user local transactional needs; PostgreSQL is a candidate if concurrency, multi-process access, or scale justifies operational overhead. Qdrant/vector database is conditional on measured retrieval need.

Define backup, encryption, schema migrations, retention, deletion, access controls, integrity, restore, and disk-pressure behavior before deployment. Avoid running multiple database services without a proven requirement and measured memory/disk budget.
