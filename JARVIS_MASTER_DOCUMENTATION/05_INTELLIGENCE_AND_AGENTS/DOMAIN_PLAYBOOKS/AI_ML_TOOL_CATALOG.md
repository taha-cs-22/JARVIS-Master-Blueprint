# AI/ML Engineering Tool Catalog

**Status:** Candidate inventory only. No installation, download, model selection, or adoption authorization.

| Layer | Candidate tools | Evaluation and acceptance gate |
|---|---|---|
| Numerics/data | NumPy, Pandas, Polars, SciPy | CPU/RAM profile, null/type semantics, license, deterministic transforms |
| Visualization | Matplotlib, Seaborn, Plotly | Accessibility, static export, sensitive-data handling |
| Classical ML | scikit-learn, XGBoost | Baseline quality, calibration, dependency and license review |
| Deep learning | PyTorch | CPU/GPU support, wheel size, memory, reproducibility, security advisories |
| NLP | Transformers, spaCy | Model/data licenses, download footprint, language coverage |
| Embeddings | sentence-transformers | Model provenance, dimension, inference cost, data egress |
| Vector search | FAISS, Qdrant | Prove retrieval benefit; compare simpler SQLite/FTS first |
| Experiment tracking | MLflow | Local-only profile, authentication, artifact retention, secret redaction |
| Dataset versioning | DVC | Remote storage privacy, cost, data duplication |
| RAG evaluation | Ragas, DeepEval | Ground-truth quality, metric validity, evaluator bias |
| Serving | FastAPI, llama.cpp, vLLM | Adapter fit, hardware, isolation, API security, resource budget |
| Agent evaluation | Custom deterministic fixtures, promptfoo-like harnesses | Reproducibility, hidden tests, prompt-injection resistance |

## Selection record
For each selected tool record exact version/commit, license/SPDX, maintainer activity, transitive dependencies, security advisories, data/network behavior, model/dataset terms, CPU/RAM/GPU/disk footprint, platform support, adapter contract, test evidence, and rollback.

## Required evaluation
Always compare to a simple baseline; separate train/validation/test; test data leakage; report calibration, robustness, uncertainty, latency, memory, and cost. Do not infer competence or production readiness from a single demo. No model/provider is selected by this catalog.
