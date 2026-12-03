# Cross-Document Validation Checklist

**Status:** Required final validation procedure; not yet fully executed.

## Identity and naming
- [ ] Unique capability IDs and canonical names.
- [ ] District, neighborhood, building, facility, service, and event IDs resolve.
- [ ] Building shorthand aliases normalize to canonical JVC-XX-BNN IDs.
- [ ] ADR IDs and status values are unique and consistent.

## Requirement traceability
- [ ] Every PRD/FR/NFR maps to a capability owner and design file.
- [ ] Every capability maps to interfaces, dependencies, data classes, permissions, resources, lifecycle, failure behavior, and tests.
- [ ] Every accepted ADR maps to affected requirements and components.
- [ ] No test is described as passing without an execution record.

## Architecture consistency
- [ ] One owner per authoritative service and data store.
- [ ] No circular critical synchronous dependencies.
- [ ] UI, City, memory, agents, and models cannot bypass policy/approval/action gate.
- [ ] Simulation and reality branches cannot mutate production.
- [ ] Presentation changes cannot alter identity or authority.

## Security and privacy
- [ ] Every external transfer has data classification, destination, scope, and policy.
- [ ] Secrets and incident evidence are excluded from documentation/repository.
- [ ] Retention/export/deletion semantics align across memory, artifacts, logs, backups, and connectors.
- [ ] Device handoff does not transfer credentials or approval authority.

## Contracts and diagrams
- [ ] JSON Schemas pass meta-schema validation and positive/negative instance tests.
- [ ] API/event versions and compatibility are explicit.
- [ ] Sequence diagrams include failure, cancellation, timeout, and recovery paths.
- [ ] Every diagram is labeled intended design, not implementation evidence.

## Repository integrity
- [ ] Markdown links resolve.
- [ ] Manifest counts match Git tree.
- [ ] Per-file checksums are generated and verified.
- [ ] Source archive provenance and reconciliation state are accurate.
- [ ] Release manifest and completeness report match actual repository state.

## Final release
- [ ] All open decisions are resolved or explicitly accepted as deferred.
- [ ] Human owner reviews the final report and approves release declaration.
- [ ] Documentation-only status remains distinct from implementation authorization.

## Partial verification completed (Batch 56; not full sign-off)

- [x] Archive register: all ten registered ZIP copies matched size, SHA-256 and entry count; unique internal paths verified.
- [x] Batch 07–08 source content: all ten Markdown documents manually compared with original ZIP members; substantive content preserved, formatting/serialization differences only. Byte identity is not claimed.
- [x] Expanded ADR references: 14/14 direct document targets resolved on the working branch.
- [x] JSON Schema basic static scan: 47/47 parse; Draft 2020-12; unique non-empty IDs; no reference keywords; basic recursive type/enum/required-properties/pattern checks reported no issues. Formal meta-schema and instance validation remain open.
- [x] Documentation-only scope and host-evidence exclusion preserved in the working branch/PR.

These completed checks do not complete the broader categories above. All unchecked repository-wide, compatibility, architecture, security, traceability and release checks remain mandatory.


## Batch 57 — source inventory evidence

- [x] Six registered Batch 01–06 ZIPs reverified for byte size, entry count and SHA-256.
- [x] Cumulative archive members deduplicated by exact content hash; 78 unique Markdown files and six unique JSON manifests inventoried.
- [x] Raw source review volume recorded: 2,407 non-empty Markdown blocks and 63,661 whitespace-delimited words.
- [ ] Map every source paragraph/decision to a canonical destination and heading.
- [ ] Record preserved, superseded, rejected, duplicate and unresolved dispositions with provenance.
- [ ] Resolve conflicts and verify no material requirement or decision was silently dropped.

Inventory evidence is recorded in `90_SOURCE_ARCHIVES/BATCH_01_06_SOURCE_INVENTORY_BASELINE.md`. The checked inventory items do not mark the unchecked semantic reconciliation items as complete.
