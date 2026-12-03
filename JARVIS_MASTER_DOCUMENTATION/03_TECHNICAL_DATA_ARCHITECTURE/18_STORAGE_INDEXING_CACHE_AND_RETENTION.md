# Storage, Indexing, Cache and Retention Architecture

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

## Storage classes
Authoritative transactional state; event/audit records; user documents/artifacts; memory/knowledge indexes; model/provider cache; temporary workspace; logs/telemetry; backup/archive. Each class declares owner, data sensitivity, durability, backup, retention, deletion, and location policy.

## Location strategy
User data location is configurable. Prefer D: or another user-selected data volume when available; avoid assuming C: has sufficient capacity. Keep application binaries, user data, cache, models, logs, and temporary files separately addressable. Record free space and growth; no automatic relocation without a verified migration plan.

## Indexing
Index only permitted data. Store source pointer, parser/version, content hash, timestamps, sensitivity, access policy, and freshness. Incremental indexing is preferred; full rebuild is bounded and cancellable. Indexes are derived and can be rebuilt from authoritative sources.

## Cache policy
Cache records have owner, purpose, sensitivity, TTL, size limit, invalidation key, and encryption/retention behavior. Cache never becomes the authoritative copy. Sensitive content is not cached by default beyond the minimum required.

## Quotas and pressure
Define per-class quotas, warning thresholds, cleanup policy, and reserved headroom. When disk pressure rises, pause nonessential indexing/model downloads/visual asset prefetch before touching authoritative records. Never delete user data to recover space automatically.

## Retention and deletion
Audio, transcripts, memory, artifacts, logs, caches, and audit have separate policies. Deletion propagates to derived indexes/caches where permitted. Audit/legal retention is explicitly governed and cannot be silently removed.

## Acceptance
Disk-full, corrupted index, stale cache, interrupted migration, backup/restore, deletion propagation, D:/C: capacity changes, and large artifact tests.
