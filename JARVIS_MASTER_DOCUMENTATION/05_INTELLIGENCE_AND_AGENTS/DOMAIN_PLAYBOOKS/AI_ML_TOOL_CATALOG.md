# AI/ML Engineering Tool Catalog

**Status:** Candidate only; no installation authorization.

| Area | Candidates | Use / gate |
|---|---|---|
| Data/numerics | NumPy, Pandas, SciPy, Polars | Data processing; profile CPU/RAM |
| Visualization | Matplotlib, Seaborn, Plotly | Analysis/reporting; accessibility/privacy |
| Classical ML | scikit-learn, XGBoost | Baselines; license/benchmark |
| Deep learning | PyTorch | Training/inference; hardware/dependency review |
| NLP | Transformers, spaCy | Language tasks; model/data terms |
| Embeddings | sentence-transformers | Semantic representation; egress review |
| Vector search | FAISS, Qdrant | Retrieval; prove need/resource fit |
| Experiment tracking | MLflow | Runs/metrics; local storage and secret redaction |
| Dataset versioning | DVC | Lineage; remote storage privacy/cost |
| RAG evaluation | Ragas, DeepEval | Evaluation; valid ground truth |
| Serving | FastAPI, vLLM, llama.cpp | Adapters/inference; isolation/hardware review |

Always compare with a simple baseline; record data provenance, leakage controls, metrics, calibration, robustness, latency, memory, and cost. No model is selected by this catalog.
