# Consistency Report

**Date:** 2026-12-03  
**Status:** Preliminary cross-document review; not final acceptance.

## Invariants reviewed
- Suggest autonomy and explicit approval are repeated across ADRs, governance, work packages, and OpenCode contract.
- Immersive, Compact, and Hidden remain locked visibility modes.
- Energy Core, Holographic Avatar, and Hybrid are presentation identities; adaptive presentation cannot change JARVIS identity or authority.
- JARVIS City is a runtime projection and not an execution authority.
- Runtime and Desktop have separate lifecycles; UI reconnect does not create a second runtime.
- Agent permissions are bounded by approved work-package scope; agent consensus is not approval.
- Simulation and reality branches are isolated from production; branch merge is a proposal, not automatic mutation.
- Personal data sovereignty governs memory, devices, connectors, export, retention, and deletion.
- Capability lifecycle and Meta-Architecture cannot self-authorize activation or permission changes.
- Local-first and cost-conscious model strategy remains a preference; no provider or infrastructure is selected by implication.

## Structural and contract inventory
- Recursive GitHub tree: 306 tracked files.
- Master capability registry: 27 capabilities.
- City: 12 districts plus Expansion Frontier.
- Specialist domain playbooks/tool catalogs: six each.
- JSON Schema files: 47.
- API/event failure semantics and data-sovereignty operations runbooks are published.
- OpenCode execution protocol and read order are published.

## Known limitations
- This is not a full semantic review of every paragraph or link.
- Historical ZIPs are not imported as raw files; the archive-to-blueprint mapping remains preliminary.
- Some historical documents may contain older or superseded assumptions; these must not silently override later locked decisions.
- JSON syntax checks do not establish Draft 2020-12 meta-schema validity or instance correctness.
- Some endpoint/event details, error sequences, migration cases, and benchmark fixtures remain conceptual or pending.

## Required final checks
Run Markdown link/path validation, unique ID validation, ADR-to-registry mapping, requirement-to-acceptance mapping, capability ownership/interface/resource checks, dependency-cycle analysis, and contradiction review. Record exceptions and their resolution. Verify every machine schema against its meta-schema and test fixtures. Human review is required before declaring a release.
