# Software Engineering Tool Catalog

**Status:** Candidate inventory only. No installation or repository modification authorization.

| Area | Candidate tools | Evaluation and acceptance gate |
|---|---|---|
| Version control | Git | Preserve user changes, reviewable diffs, protected branches |
| Python quality | pytest, Ruff, mypy, coverage | Version compatibility, deterministic tests, config alignment |
| JS/TS quality | Vitest, ESLint, Prettier, TypeScript | Match project lockfile/toolchain, no global install |
| UI automation | Playwright | Isolated profile, local fixture, browser version control |
| API/property tests | Schemathesis, Hypothesis | Mock external services, bounded generation |
| Dependency hygiene | pip-audit, npm audit, Renovate | Updates remain proposals; verify false positives |
| Build systems | npm, uv, Poetry, CMake | Lockfile integrity, reproducible output, disk budget |
| Documentation | MkDocs, Sphinx, Mermaid | Link validation, versioning, diagrams render |
| Observability | OpenTelemetry | Correlation IDs, secret redaction, minimal telemetry |
| Embedded data | SQLite | Transactions, migrations, backup and integrity |
| Packaging | PyInstaller, Briefcase, native packaging tools | License, signing, update/rollback, clean install |
| Security review | Semgrep, CodeQL, Bandit | Scope, rule quality, false-positive analysis |

## Required workflow
Requirements → design/ADR → isolated workspace → implementation → focused tests → integration/security/regression → independent review → acceptance evidence. Every tool must declare version, license, side effects, permissions, data/network behavior, resource budget, and rollback.

Tool availability does not authorize repository modification, package installation, commit, push, merge, or deployment.
