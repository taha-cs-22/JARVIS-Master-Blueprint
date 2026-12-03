# Technology Decisions, Benchmarks and Open Items

**Status:** Candidate register; no new technology selection. **Implementation authorization:** None.

| Area | Candidate/reference | Decision status | Required evidence |
|---|---|---|---|
| Agent/runtime reuse | OpenJarvis | Candidate | License, module fit, security, integration cost |
| Cumulative memory | Hindsight adapter | Adapter direction approved; backend deferred | Contract tests, privacy, hosting/cost |
| Realtime voice | Pipecat or LiveKit Agents | Not selected | Latency, interruption, resource and license benchmark |
| Wake word | openWakeWord | Candidate | False accept/reject, local footprint |
| STT | faster-whisper | Candidate | Egyptian dialect WER, latency, memory |
| Coding agents | OpenHands SDK | Candidate | Isolation, tool boundaries, resource cost |
| Vector retrieval | Qdrant | Conditional | Recall/precision benefit vs footprint |
| App integrations | Composio | Conditional | Permissions, privacy, connector security |

## Evaluation protocol
Pin exact versions and hashes; review license and maintenance; inspect dependency tree; threat model network/data access; benchmark on target hardware; test failure/recovery; compare against simpler baseline; document limitations. No adoption based on popularity alone.

## Constraints
No local model runtime/download now. No paid service or infrastructure without approval. Do not adopt both competing voice frameworks automatically.
