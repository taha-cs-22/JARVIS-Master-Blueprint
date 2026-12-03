# AI and Machine Learning Engineering Playbook

**Status:** APPROVED DESIGN SCOPE. **Implementation authorization:** None.

## Competency map
Linear algebra; calculus; probability/statistics; optimization; Python/data tooling; data quality; feature engineering; classical ML; neural networks; NLP; embeddings; retrieval; RAG; agent systems; inference serving; evaluation; monitoring; privacy; responsible AI.

## Progressive learning path
1. Math refresh: vectors, matrices, derivatives, probability, distributions, estimation, hypothesis testing.
2. Data foundations: Python, NumPy, Pandas/Polars, visualization, SQL, data validation, reproducible notebooks.
3. Classical ML: regression, classification, clustering, trees/ensembles, feature engineering, cross-validation, leakage prevention.
4. Deep learning: tensors, backpropagation, optimizers, regularization, architectures, training diagnostics.
5. NLP and retrieval: tokenization, embeddings, similarity, reranking, chunking, retrieval metrics.
6. RAG: source ingestion, provenance, retrieval, citations, grounded generation, evaluation.
7. Agents: tool schemas, planning, state, memory boundaries, prompt-injection resistance, approval gates, deterministic evaluation.
8. Deployment: inference APIs, batching, caching, monitoring, drift, privacy, latency and cost controls.

## Project ladder
- Tabular baseline with leakage tests and error analysis.
- Text classifier with calibration and held-out data.
- Embedding retrieval system with Recall@k/MRR/nDCG evaluation.
- Mini-RAG with citations, refusal on unsupported claims, and source freshness.
- Agent using deterministic tools and strict JSON contracts.
- Multi-provider gateway benchmark under a fixed budget.
- Monitoring dashboard with drift, latency, and cost signals.

## Model evaluation
Use task-specific metrics; compare against simple baselines; separate train/validation/test; prevent data leakage; calibrate confidence; inspect subgroup/bias behavior where appropriate; run robustness and adversarial tests; record model/provider/version, prompts, tools, dataset hashes, seeds, and hardware.

## Agent safety
Tool outputs, retrieved documents, and model-generated plans are untrusted. Agents propose typed actions; runtime enforces identity, policy, approval, scope, budget, and audit. Memory similarity is not truth. Model confidence is not evidence. Fallback routing cannot widen data access.

## Resource constraints
Benchmark on the actual target machine. Separate CPU, RAM, GPU/VRAM, disk, network, tokens, and cost. On constrained integrated-graphics hardware, prefer hosted low-cost providers initially where data policy permits; local model downloads and heavy runtimes remain deferred unless separately approved.

## Evaluation rubric
Data/provenance 15%; baseline and methodology 15%; task quality 20%; calibration/uncertainty 15%; robustness/safety 15%; reproducibility 10%; resource efficiency 10%.

## Acceptance
A reproducible experiment with baseline, held-out evaluation, error analysis, source provenance, resource report, security review, and explicit limitations. No anecdotal demo is sufficient evidence of production readiness.
