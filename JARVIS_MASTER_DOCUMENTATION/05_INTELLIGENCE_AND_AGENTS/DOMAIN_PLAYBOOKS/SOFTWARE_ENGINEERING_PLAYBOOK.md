# Software Engineering Playbook

**Status:** APPROVED DESIGN SCOPE. **Implementation authorization:** None.

## Mission
Design, build, test, maintain, explain, and evolve reliable software through evidence-driven engineering and bounded changes.

## Competency map
Programming fundamentals; OOP and functional design; algorithms/data structures; Git; debugging; testing; SQL/data modeling; APIs; concurrency; architecture; security; performance; packaging; CI/CD; observability; accessibility; maintainability; documentation; licensing and supply-chain security.

## Progressive levels
- **L0 Foundations:** syntax, types, control flow, functions, basic debugging.
- **L1 Builder:** small programs, data structures, OOP, Git, unit tests.
- **L2 Application Developer:** CLI/desktop/API, persistence, error handling, integration tests.
- **L3 System Engineer:** modular architecture, concurrency, event-driven design, migrations, performance.
- **L4 Reliability Engineer:** threat modeling, observability, resilience, deployment, recovery, compatibility.
- **L5 Reviewer/Architect:** architecture trade-offs, design review, security review, maintainability, migration strategy.

## Engineering lifecycle
Intake → inspect repository and baseline → clarify requirements/non-goals → map affected components → design alternatives → ADR where needed → bounded work package → isolated branch/workspace → implementation → focused tests → independent review → security/dependency checks → acceptance → human merge/release decision.

## Required engineering artifacts
Requirement traceability; component map; interface/schema changes; ADR; migration plan; tests; dependency/license delta; security notes; performance evidence; operational diagnostics; changelog; rollback instructions.

## Coding standards
Prefer simple explicit designs; stable typed contracts; deterministic tests; clear ownership; structured errors; bounded timeouts/retries; cancellation; idempotency; no hidden global state; no secrets in logs; no fake telemetry; no broad catch-and-continue behavior that masks critical failures.

## Testing ladder
Unit tests → contract tests → integration tests → end-to-end workflow → security and privacy tests → resource/performance tests → accessibility checks → recovery/rollback drills. Distinguish flaky, skipped, blocked, and failed tests. Never describe a partial suite as fully green.

## Project ladder
1. Tested CLI with parsing and validation.
2. Data-structure/algorithm exercise suite.
3. Database-backed local application.
4. API service with auth boundaries and contract tests.
5. Desktop application with background runtime lifecycle.
6. Plugin/adapter framework with capability registry.
7. Event-driven multi-agent workflow simulation.
8. Resilient application with recovery and observability.
9. Maintainable end-to-end product with reproducible build and release dossier.

## Evaluation
Functional correctness; edge-case handling; tests and regressions; architecture fit; security; maintainability; performance; accessibility; reproducibility; resource cost; documentation quality.

## Boundaries
No force push, protected-branch bypass, broad staging, unapproved dependency install, credential handling, deployment, publication, or external system mutation. Approval is bound to exact paths/actions and must be renewed when scope changes.
