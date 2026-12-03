# Domain Benchmark and Evaluation Protocol

**Status:** APPROVED DESIGN baseline. No benchmark execution or competence claim is implied.

## 1. Evaluation dimensions
Correctness, completeness, evidence quality, calibration, uncertainty disclosure, reproducibility, security, privacy, maintainability, user value, latency, resource consumption, and total cost. Domain-specific weighting must be documented before the benchmark is run.

## 2. Dataset governance
Every dataset records owner/license/consent, provenance, collection date, sensitivity, permitted use, retention, transformations, deduplication, known bias, train/validation/test split, and content hash. Do not place personal or confidential records in public benchmark corpora without authority. Keep held-out evaluation fixtures separate from prompt examples.

## 3. Task construction
A task contains objective, context, allowed inputs/tools, exclusions, expected artifacts, rubric, hidden tests, negative controls, resource/time budget, and stop conditions. Avoid benchmark leakage by versioning task statements and keeping scoring labels out of agent context.

## 4. Scoring
Use rubric dimensions with anchored levels and evidence citations. Report raw metrics and uncertainty, not one opaque aggregate score. Include failure analysis and representative false positives/negatives. Human review is mandatory for consequential conclusions.

## 5. Reproducibility manifest
Record task/dataset hashes, model/provider/version, prompt/template version, tool versions, runtime commit, hardware, OS, seed, resource budget, start/end time, run status, raw artifacts, scoring version, evaluator, and deviations.

## 6. Release gates
A capability may be labeled benchmarked only after minimum coverage, held-out tests, negative controls, repeatability, calibration review, security review, and independent scoring. A benchmark score never grants permissions, professional certification, or production authority.
