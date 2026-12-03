# Quality Gates and Acceptance

**Status:** APPROVED DESIGN  
**Provenance:** Newly authored quality framework.  
**Implementation authorization:** None.

## Test layers
- Contract tests for schemas and service boundaries.
- Unit tests for deterministic policy, state machines, and transformations.
- Integration tests for approvals, audit, memory adapters, event delivery, and recovery.
- End-to-end tests for voice → clarification → proposal → approval → mission → verified result.
- Security tests for authorization, isolation, prompt injection, secret handling, and fail-closed behavior.
- Accessibility tests for captions, keyboard navigation, contrast, scaling, and reduced motion.
- Performance tests on target hardware and constrained resource profiles.
- Evaluation benchmarks for Arabic/Egyptian speech, model routing, agent evidence quality, and task outcomes.

## Acceptance record
Each gate records requirement IDs, build/version, environment, commands, exact test selection, counts, skips, failures, artifacts, reviewer, date, limitations, and decision.

## No false-green policy
A selected test subset is not the full suite. Skips must be classified. A green test run does not prove absence of vulnerabilities or host compromise. No acceptance claim without reproducible evidence and human sign-off where required.
