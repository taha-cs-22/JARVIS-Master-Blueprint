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
