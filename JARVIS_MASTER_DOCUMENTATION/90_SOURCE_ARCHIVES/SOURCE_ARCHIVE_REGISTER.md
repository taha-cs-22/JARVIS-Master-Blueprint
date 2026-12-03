# JARVIS Source Archive Register

**Purpose:** Record exact source archives located in the user's ChatGPT Library for later verbatim import.  
**Status:** INVENTORIED — NOT YET IMPORTED INTO GITHUB.  
**Date:** 2026-12-03

The following source archives were materialized and inspected locally. SHA-256 values are computed from the exact ZIP bytes. Entry counts are ZIP members, including manifests/indexes; cumulative archives intentionally repeat earlier batch content.

| Archive | Bytes | ZIP entries | SHA-256 |
|---|---:|---:|---|
| JARVIS_Documentation_Batch_01.zip | 45,668 | 12 | `ef872b889c7cdb015c05fd44fc7a209b34accbfe52ff1a5eb8ce2122cdacbe90` |
| JARVIS_Documentation_Batch_02.zip | 47,929 | 15 | `5587390b085cae56024f11163db98e4cfcb64f40ef0047b652e05b787ed943f8` |
| JARVIS_Documentation_Batch_03_Cumulative.zip | 118,111 | 37 | `05a422af7012f57be5221f4c135d20173caa934b96f131491e67315adc503a02` |
| JARVIS_Documentation_Batch_04_Cumulative.zip | 38,975 | 15 | `22d3a5fdb941f1795348bfecdf46128204fe2b01d9526e2c844dc349ad6f06f8` |
| JARVIS_Documentation_Batch_05_Cumulative.zip | 64,850 | 28 | `5bd8254c0f8eeba604ef313750b6aff31204abbcb4dcb7e94617fb0fce3d7512` |
| JARVIS_Documentation_Batch_06_Cumulative.zip | 105,405 | 45 | `2c828d6306ced599389b65076d8abc88bed139b16b9a9d6b2c04d62d405d1b9f` |
| JARVIS_Documentation_Batch_07_Cumulative.zip | 135,856 | 58 | `287776323818c75f3c84754aba0c763d75a982ba40a34d5a343602d40b1d1e20` |
| JARVIS_Documentation_Batch_08_Cumulative.zip | 27,963 | 13 | `671daf129cd939439810be39b6eaeeaa4a94112653345eb14e37188a87886ed8` |

## Archive interpretation
- Batch 01 contains product foundation, requirements, system context, master architecture, principles, ADRs, and entry-point manifests.
- Batch 02 contains the detailed Civilization City map, spatial hierarchy, district/neighborhood directories, building standard, selected district blueprints, economy, transit, history, and governance.
- Batch 03 is cumulative and includes Batches 01–02 plus voice/human-experience specifications.
- Batch 04 contains the technical/data architecture set.
- Batch 05 is cumulative: technical/data plus security/governance/reliability.
- Batch 06 is cumulative: technical/data, security/governance/reliability, and infrastructure/deployment/resource architecture.
- Batch 07 is cumulative and includes those architecture sets plus Phase 07 repository reuse/adapter/verification documents.
- Batch 08 contains implementation blueprint/work-package/quality docs and runtime intelligence/agent/memory architecture docs, with indexes/manifests.

## Inventory findings

Across the eight ZIP archives there are **223 total ZIP entries**. Because Batches 03–08 are cumulative, deduplication by SHA-256 yields **110 unique content blobs**. The archives were materialized in the working environment and their member names, byte sizes, and ZIP-level hashes were checked. This inventory does not mean every original paragraph has been reconciled into the current blueprint.

The preliminary mapping from archive groups to current specifications is in [Archive-to-Blueprint Reconciliation](ARCHIVE_TO_BLUEPRINT_RECONCILIATION.md). It explicitly distinguishes mapped subject areas from complete content reconciliation.

## Import policy
1. Preserve each batch's exact source archive or extracted original files without editing.
2. Deduplicate cumulative copies only in the normalized integration layer; retain provenance to every source archive.
3. Do not overwrite newly authored integration documents with historical text.
4. Record per-file SHA-256 after import and compare against extracted source bytes.
5. Keep the source archives in the user's Library until their exact bytes are committed to GitHub. This register is not proof of upload.


## Batch 07–08 document recovery status (2026-12-03)
The following 10 Markdown source documents were recovered from the extracted Batch 08 cumulative archive and republished at their original documentation paths:
- Batch 07: Implementation Blueprint; Component Adoption & Repository Strategy; Work Package & Approval Standard; Quality Gates & Runtime Acceptance; Batch 07 Change Log & Manifest.
- Batch 08: Runtime Architecture; Intelligence & Model Gateway; Agent Workforce & Orchestration; Memory & Knowledge Architecture; Batch 08 Change Log.

**Important:** Their textual content has been recovered and republished. Exact byte-for-byte equivalence and per-file SHA-256 verification against the ZIP members have not yet been completed. The three archive-level packaging files (`MASTER_INDEX.md`, `README.md`, `MANIFEST_SHA256.txt`) are retained in the original ZIP and are not yet copied into the current repository. The raw ZIP archives themselves are not committed to GitHub.

The current expanded runtime architecture and later approved decisions are recorded separately in `08_RUNTIME_INTELLIGENCE_AND_AGENT_WORKFORCE/JARVIS_Runtime_Architecture_Expanded_Addendum.md` and `BATCH_07_08_CURRENT_DECISION_RECONCILIATION.md`.
