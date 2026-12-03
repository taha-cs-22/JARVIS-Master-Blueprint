# Technology Selection and Tool Catalog

**Status:** Candidate inventory; no new technology is selected or approved for installation.

## Evaluation gates
Exact repository/version; license and notices; maintenance; security advisories; dependency footprint; data flow/telemetry; network egress; Windows compatibility; CPU/RAM/disk/GPU requirements; test quality; adapter fit; operational burden; cost; exit/rollback.

## Candidates
| Area | Candidate | Current position |
|---|---|---|
| Memory | Hindsight | Adapter direction; deterministic mock first; real backend deferred |
| Wake word | openWakeWord | Candidate; local false-accept/reject benchmark required |
| STT | faster-whisper | Candidate; Egyptian Arabic benchmark required |
| Realtime voice | Pipecat or LiveKit Agents | Compare; do not adopt both automatically |
| Agent execution | OpenHands SDK | Candidate for bounded software tasks; isolation review |
| Vector search | Qdrant | Conditional; demonstrate need and resource fit |
| External integrations | Composio | Conditional; connector scope/privacy review |
| Reusable agent patterns | OpenJarvis | Selective reference/reuse candidate, not JARVIS replacement |

## Tool registry requirements
Every tool records purpose, owner, version, license, schemas, permissions, side effects, network endpoints, data classes, resource budget, timeout, cancellation, idempotency, audit, and lifecycle.

## Selection decision
A candidate remains unselected until a documented ADR records evidence, trade-offs, alternatives, risks, benchmark results, explicit user approval, and rollback. No installation, service deployment, model download, or paid API call is authorized by this catalog.
