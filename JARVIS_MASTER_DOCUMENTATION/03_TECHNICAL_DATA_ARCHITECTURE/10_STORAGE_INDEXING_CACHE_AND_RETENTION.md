# Storage, Indexing, Cache & Retention Architecture

**Document ID:** JVC-TA-010  
**Status:** Design specification

## 1. Purpose

Define persistence responsibilities and data lifecycle without prematurely committing to a database or storage engine. The first implementation should minimize operational burden while preserving a path to specialized stores.

## 2. Storage classes

- Transactional domain state: missions, approvals, identities, projects and registry state.
- Append-oriented audit records: decisions and consequential actions.
- Event/outbox records: durable event publication and replay.
- Artifact storage: files, generated documents, media and snapshots.
- Search/index data: lexical indexes, embeddings and graph projections.
- Cache: disposable derived data with explicit TTL and invalidation.
- Memory backend: Hindsight adapter-managed records.
- Configuration/secrets: validated configuration and protected secret references.

## 3. Baseline strategy

Begin by evaluating a reliable local transactional store and filesystem artifact storage. Add a dedicated vector index, graph store, message broker or distributed database only when measured needs justify complexity. The architecture must permit migration through adapters and exportable schemas.

## 4. Storage location and quotas

Storage roots must be configurable. The current user prefers D: for substantial project data because C: has limited free space; however, this is an environment preference, not a hardcoded product assumption.

Define quotas for:
- database and transaction logs;
- artifacts and versions;
- embeddings and indexes;
- caches;
- audio retention;
- diagnostics and telemetry;
- backups and recovery snapshots.

Maintain a reserved free-space threshold. If storage approaches the threshold, pause nonessential indexing, cache growth and media generation before jeopardizing audit or core state.

## 5. Indexing

Indexes are derived data. Each index records source version, schema/model version, build timestamp and completeness. Rebuild must be deterministic enough to verify and must not mutate source records. Incremental indexing uses checkpoints and idempotent upserts.

## 6. Cache policy

Every cache declares:
- key namespace;
- data classification;
- source of truth;
- TTL or invalidation rule;
- maximum size;
- encryption/access requirements;
- behavior when stale.

Never cache authorization decisions beyond their valid policy version/expiry. Do not use stale cached permission as authority.

## 7. Retention and deletion

Retention is class-specific and user-configurable where appropriate. Define separate policies for:
- conversation history;
- audio buffers and recordings;
- mission artifacts;
- audit records;
- source snapshots;
- embeddings and retrieval traces;
- memories;
- crash dumps and logs.

Deletion must propagate to derived indexes and caches. If an immutable audit reference must remain, retain only the minimum permitted metadata and explain the distinction between deleted content and retained audit evidence.

## 8. Backup and recovery

Backups should include transactional state, configuration excluding recoverable secrets, required artifacts, audit data and migration metadata. Indexes may be rebuilt if source data is preserved. Define backup frequency, retention, encryption, integrity verification and restore tests.

A backup is not proven usable until a restore test succeeds. Store recovery manifests with versions, hashes, timestamps and dependency information.

## 9. Migration

Migrations require:
- source and target schema versions;
- preflight compatibility checks;
- backup and free-space checks;
- dry-run report;
- exclusive lock or concurrency strategy;
- progress and resumability;
- post-migration integrity checks;
- rollback or forward-repair plan.

Never delete the old data until verification and an explicit retention decision.

## 10. Acceptance criteria

- Storage usage is visible by category.
- Quotas prevent cache/index growth from exhausting the disk.
- Indexes can be rebuilt from authoritative sources.
- Backup integrity and restore are tested.
- Retention removes eligible derived copies.
- Migration can stop safely and report exact state.
