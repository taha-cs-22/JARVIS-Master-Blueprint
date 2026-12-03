# Software Engineering Playbook

**Status:** APPROVED DESIGN SCOPE. **Implementation authorization:** None.

## Mission
Design, build, test, maintain, and explain reliable software through evidence-driven engineering.

## Competency map
Programming fundamentals; OOP and functional design; algorithms/data structures; Git; testing; databases and SQL; APIs; concurrency; architecture; security; performance; packaging; CI/CD; observability; maintainability; documentation.

## Learning sequence
Small programs → data structures → tested CLI → database-backed service → API and integration tests → desktop application → modular architecture → distributed-system simulation → production-readiness review.

## Engineering workflow
Requirements → design options → architecture decision → work packages → branch/workspace → implementation → automated tests → independent review → security/dependency scan → acceptance → release proposal.

## Quality rules
Prefer simple maintainable designs; typed contracts; deterministic tests; explicit errors; bounded retries/timeouts; structured logs without secrets; migrations with rollback; no hidden global state; no fake metrics.

## Projects
Task manager CLI; local REST service; searchable knowledge app; event-driven desktop workflow; plugin/adapter framework; resilient sync prototype.

## Evaluation
Functional correctness, edge cases, test coverage quality, maintainability, security, performance, accessibility, reproducibility, and traceability to requirements. No commit, merge, or deployment beyond approved scope.
