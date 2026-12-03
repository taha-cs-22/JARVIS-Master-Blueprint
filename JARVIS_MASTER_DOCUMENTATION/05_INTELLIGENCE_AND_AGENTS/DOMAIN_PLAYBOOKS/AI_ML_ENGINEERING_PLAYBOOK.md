# AI and Machine Learning Engineering Playbook

**Status:** APPROVED DESIGN SCOPE. **Implementation authorization:** None.

## Competency map
Linear algebra; calculus; probability/statistics; data cleaning; feature engineering; classical ML; neural networks; optimization; evaluation; NLP; embeddings; retrieval; RAG; agent design; inference serving; monitoring; privacy and responsible AI.

## Learning sequence
Math refresh → NumPy/Pandas/visualization → classical ML baselines → deep learning fundamentals → NLP and embeddings → retrieval evaluation → RAG → tool-using agents → deployment and monitoring.

## Project ladder
Tabular baseline with leakage checks; text classifier; embedding search; retrieval benchmark; Mini-RAG with citations; agent with deterministic tools; model gateway with fallback; evaluation and drift monitor.

## Evaluation
Data provenance; train/test separation; leakage; baseline comparison; appropriate metrics; calibration; robustness; reproducibility; latency; memory/compute cost; safety; user task success.

## Rules
Never claim model quality from anecdotal demos. Report dataset limitations and uncertainty. Protect private data. External model APIs require data-class and provider review. A model response is untrusted until validated.

## Acceptance
Reproducible pipeline, baseline, independent test set, error analysis, resource report, and clear deployment constraints.
