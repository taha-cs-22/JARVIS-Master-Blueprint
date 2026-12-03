# OpenJarvis Technical Assessment — Candidate-Only Review

**Status:** Candidate/reference only. **Adoption:** Not approved. **Installation/execution:** Not authorized.

## 1. Intended evaluation scope
OpenJarvis is being considered for selective architectural patterns or components that may accelerate JARVIS: agent/tool abstractions, memory/knowledge patterns, learning traces, scheduling, telemetry, security guardrails, MCP/API integration and desktop workflows. It is not a replacement for JARVIS product identity, runtime ownership, governance, memory semantics or City.

## 2. What must be verified
Before relying on any claim, record exact upstream repository URL, commit/tag, release, retrieval date, license file/SPDX expression, maintainers, release cadence, issue activity, dependency graph, Python/Node requirements, supported OS, build scripts, default network behavior, telemetry, data retention, tool execution model and security advisories.

## 3. Architectural fit
Map each candidate component to one JARVIS owner:
- Agent orchestration → Agent Workforce/Mission Engine adapter.
- Tool/MCP integration → Tool Registry and governed adapter runtime.
- Memory → Hindsight/JARVIS Memory adapter only; no parallel memory authority.
- Scheduling → Resource Scheduler contract, not an independent scheduler of record.
- Telemetry → Observability/Audit contracts; do not merge diagnostic logs with authoritative audit.
- Desktop integration → compare with DODAIOS shell reuse strategy; do not replace existing Desktop without baseline audit.

## 4. Mandatory security tests
Test prompt injection through retrieved content/tool output; unauthorized tool invocation; scope widening; secret access; cross-project memory leakage; sandbox escape assumptions; untrusted package/install scripts; network egress; replay; cancellation; and audit completeness. Verify the framework cannot bypass Suggest mode or create approval.

## 5. Resource/Windows tests
Measure idle/peak RAM, CPU, disk, worker concurrency, startup overhead and latency on the actual target machine. Verify Windows compatibility and process lifecycle. No NVIDIA/CUDA assumption. Avoid parallelizing heavyweight prototypes.

## 6. Decision criteria
Adopt only a narrowly scoped component if it demonstrably outperforms a simpler native adapter on quality, maintainability, security and resource fit. Otherwise extract a pattern, retain as reference, defer or reject. Exact license and security review are hard gates.

## 7. Current decision
No OpenJarvis component is selected. No dependency installation, code import, service activation or permission change is authorized. A future recommendation must include exact version, license, architecture mapping, data flow, threat model, benchmark, resource cost, migration, rollback and ADR.
