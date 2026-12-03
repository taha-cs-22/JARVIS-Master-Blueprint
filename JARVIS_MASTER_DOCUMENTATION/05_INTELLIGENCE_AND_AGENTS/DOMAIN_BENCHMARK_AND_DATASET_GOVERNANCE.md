# Domain Benchmark and Dataset Governance

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

## Benchmark package
Benchmark ID/version; domain and competency; task definition; input dataset reference/hash; license/consent; split strategy; baseline; metrics; rubric; negative controls; contamination policy; environment; resource budget; expected output schema; evaluator; review date.

## Dataset classes
Public licensed; user-owned; synthetic; consented evaluation recordings; restricted/confidential. Each class has access, retention, and permitted-use rules. No dataset is accepted solely because it is downloadable.

## Evaluation principles
Use held-out cases, representative difficulty, negative controls, adversarial ambiguity, and error taxonomy. Avoid leakage between training/reference materials and evaluation labels. Report confidence intervals where sample size supports them; otherwise disclose limitations.

## Domain-specific measures
- Cybersecurity: scope correctness, detection precision/recall, false-positive burden, remediation validity, reproducibility.
- Software engineering: task success, test quality, maintainability, regressions, security, runtime cost.
- AI/ML: data leakage, metric appropriateness, calibration, robustness, drift, latency/cost.
- Cloud/systems: availability, least privilege, recovery, observability, cost, configuration drift.
- Business: assumption traceability, customer evidence, unit-economics correctness, scenario sensitivity.
- Research: citation validity, method reproducibility, statistical correctness, uncertainty, bias.

## Governance
Benchmark results are versioned evidence, not a permanent competence guarantee. A model/provider update requires regression testing. Do not publish private benchmark data or user recordings. Human review is required for consequential domain claims.
