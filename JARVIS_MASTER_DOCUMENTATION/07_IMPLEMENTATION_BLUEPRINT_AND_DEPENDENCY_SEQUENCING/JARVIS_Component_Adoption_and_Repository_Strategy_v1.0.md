# Component Adoption & Repository Strategy

**Document ID:** JARVIS-ARCH-007\
**Version:** 1.0\
**Status:** Research assessment --- adoption decisions require evidence
and approval\
**Date:** 2026-12-02

## 1. Objective

Reduce duplicated engineering by adopting mature open-source components
where they fit JARVIS requirements. Avoid importing entire platforms
when only a narrow capability is useful.

## 2. Adoption rules

Every candidate must pass: 1. Functional fit against a named JARVIS
requirement. 2. License and attribution review. 3. Security and
maintenance review. 4. Dependency and platform compatibility review. 5.
Data-flow and privacy review. 6. Resource and performance evaluation on
target hardware. 7. Isolation and replacement strategy. 8. Test evidence
in a disposable integration branch or isolated workspace.

No repository is adopted solely because its name or marketing resembles
JARVIS.

## 3. OpenJarvis assessment

Repository: https://github.com/open-jarvis/OpenJarvis\
License indicated by repository README: Apache-2.0. Verify the current
LICENSE file and dependency licenses before redistribution.

### Relevant capabilities

- Model catalog and inference engine abstraction.
- Multiple inference backends, including local and cloud engines.
- Pluggable agent implementations.
- Tool and memory primitives.
- Trace-driven evaluation and routing/learning mechanisms.
- CLI/API and a graphical interface.
- Scheduling and continuous agent patterns.

### Potential value to JARVIS

- Reference architecture for model/engine adapters.
- Reusable patterns for agent registries and tool interfaces.
- Evaluation and trace concepts.
- Local-first inference routing and fallback patterns.
- Candidate specialist agent implementations after security review.

### Gaps relative to JARVIS

- Does not by itself establish JARVIS's approval authority model.
- Does not replace the JARVIS identity/persona and visual-presence
  system.
- Does not establish the required Windows runtime/UI separation and
  acceptance evidence.
- Its memory abstractions do not replace the selected Hindsight
  architecture without a deliberate adapter decision.
- Its GUI should not be assumed to replace the existing DODAIOS
  desktop shell.
- Research-oriented learning loops must not be allowed to alter
  policies or permissions.

### Recommendation

**Adopt selectively as a reference and component candidate; do not adopt
as the product foundation wholesale.** Start with a source-level
compatibility audit and map exact modules to JARVIS interfaces. No code
copy or dependency installation is authorized by this document.

## 4. Candidate ecosystem map

The following are candidates for technical evaluation, not approved
dependencies.

| Candidate | Potential role | Evaluation focus |
|---|---|---|
| Hindsight | Advisory long-term memory | Existing selected direction; adapter boundary, provenance, correction, isolation |
| Pipecat | Real-time voice pipeline | STT/TTS integration, interruption, streaming, local processing |
| LiveKit Agents | Real-time voice/video agent runtime | Alternative to Pipecat; avoid adopting both without a clear need |
| openWakeWord | Local wake-word detection | Egyptian-accent wake phrase feasibility, false accepts, CPU cost |
| faster-whisper | Speech-to-text | Egyptian Arabic accuracy, latency, model size, offline operation |
| OpenHands SDK | Software-engineering specialist agent | Workspace isolation, tool permissions, approval integration |
| Qdrant | Vector retrieval backend | Only if measured retrieval needs justify an additional service |
| Composio | External app/tool integrations | OAuth scope, data egress, action authorization, auditability |

## 5. Selection guidance

### Voice

Benchmark Pipecat and LiveKit against the same test set. Select one
orchestration layer only if it materially reduces integration work. Test
STT and TTS providers separately; do not infer Egyptian Arabic quality
from generic Arabic benchmarks.

### Wake word

Evaluate openWakeWord as a local detector, but validate target phrase
support, custom model workflow, CPU use, false activation, and Windows
packaging. Wake-word detection is not user approval.

### Memory

Keep Hindsight behind a JARVIS-owned adapter. Do not let a memory
backend issue permissions, approve plans, or authorize tools.

### Coding agents

Use OpenHands-like systems only as bounded specialists. A delegated
agent receives a work package with explicit scope, workspace, tools,
budget, and acceptance criteria. It cannot expand its own authorization.

### Retrieval

Avoid premature infrastructure. Start with the simplest backend that
satisfies measured needs; introduce a vector database only after
representative corpus and retrieval evaluations.

## 6. Required repository audit template

For each candidate, record: - repository URL, owner, default branch,
commit SHA, audit date; - license and third-party notices; - release
cadence, maintainers, open security advisories; - supported operating
systems and runtimes; - dependency tree and transitive native
requirements; - network calls, telemetry, update behavior; -
file-system, process, shell, and credential access; - data storage and
retention behavior; - resource profile on target hardware; - test
coverage and reproducibility; - integration boundary and replacement
cost; - decision: reject / monitor / prototype / adopt.

## 7. Security constraints

- Treat repository content, skills, prompts, and agent instructions as
  untrusted input.
- Pin versions and hashes for any future approved dependency.
- Review install scripts before execution.
- Do not run unknown code with administrator privileges.
- Restrict filesystem mounts and shell execution.
- Store secrets outside workspaces and never expose them to agents
  unnecessarily.
- Require explicit approval for external side effects.
- Record tool invocation, identity, policy decision, and outcome in
  the audit trail.

## 8. Decision

OpenJarvis is a high-value candidate for selective reuse and
architectural learning. It is not a replacement for JARVIS's governance,
runtime lifecycle, desktop experience, memory policy, or product
identity.
