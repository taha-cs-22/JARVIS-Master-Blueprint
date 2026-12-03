# OpenCode Phased Handoff and Gates

**Status:** Planning guidance. **Implementation authorization:** None.

## Before implementation
OpenCode must read the repository contract and full relevant specifications, inspect current source, identify existing reusable services, and produce a gap analysis. Do not assume documentation equals current code.

## Baseline and safety gate
Verify repository state, branch, working tree, secrets, dependencies, test selection, runtime state, and host safety. P3 and host-security acceptance are separate prerequisites. If the host incident is unresolved, stop host-mutating work.

## Work package gate
For each proposed change, list exact files, purpose, dependencies, existing components to reuse, new dependencies, data movement, permission scope, resource impact, tests, evidence, rollback, and stop conditions. Ask for explicit approval of the exact scope.

## Execution gate
Implement in small isolated changes. Keep mocks deterministic. No self-approval, broad tool access, hidden network calls, or unapproved package installs. Do not combine unrelated features into one work package.

## Verification gate
Run focused tests first, then relevant integration/security/performance/accessibility suites. Report exact test commands, counts, skips, failures, environment, and evidence. Never describe partial green as full green.

## Completion gate
Update code docs, ADRs, manifest, changelog, traceability, and acceptance evidence. Verify no secret or sensitive incident artifact is staged. Present the resulting diff and wait for human release/deployment approval.
