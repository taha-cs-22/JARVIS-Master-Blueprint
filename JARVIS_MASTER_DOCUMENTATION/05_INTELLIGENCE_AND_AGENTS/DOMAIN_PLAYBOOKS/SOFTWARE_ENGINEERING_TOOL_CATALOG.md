# Software Engineering Tool Catalog

**Status:** Candidate only; no installation authorization.

| Area | Candidates | Use / gate |
|---|---|---|
| Version control | Git | Reviewable branches/diffs; protect user changes, no force push |
| Python | pytest, Ruff, mypy, coverage | Tests/lint/types; pin versions |
| JS/TS | Vitest, ESLint, Prettier, TypeScript | Tests/lint/format/types; match project toolchain |
| UI tests | Playwright | Isolated test environment/account |
| API/property tests | Schemathesis | Mock external services |
| Dependency hygiene | pip-audit, npm audit, Renovate | Updates are proposals, not automatic |
| Build | npm, uv, Poetry, CMake | Reproducible builds and lockfiles |
| Documentation | MkDocs, Sphinx, Mermaid | Link/version validation |
| Observability | OpenTelemetry | Correlation with redaction |
| Embedded data | SQLite | Backup/migration/integrity review |

Workflow: requirements → design/ADR → isolated workspace → implementation → focused tests → integration/security/regression → independent review → acceptance evidence. Tool availability does not authorize repository modification.
