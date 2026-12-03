# ADR-0011 — Technology Selection by Benchmark

**Status:** Benchmark Required. **Implementation authorization:** None.  
**Historical source:** JARVIS-ADR-016.

## Context
Voice engines, local inference, 3D rendering, storage, event transport and other performance-sensitive components affect quality, privacy, resource fit and maintenance.

## Decision
Do not select technology by brand, popularity or demo. Require comparative evaluation on representative workloads and target hardware.

## Required evidence
Exact version/commit; license; maintenance; dependency/security review; hardware/OS; workload/fixtures; quality; latency percentiles; CPU/RAM/GPU/disk/network; privacy/data egress; cost; reliability; compatibility; integration burden; rollback and exit path.

## Hard gates
Unknown license, undisclosed data transfer, unsafe permissions, incompatible runtime, unacceptable reliability or unbounded cost blocks adoption regardless of aggregate score.

## Consequences
STT/TTS, Pipecat vs LiveKit, renderer, local model runtime, database/vector/graph, event transport, IPC and installer remain open. A later ADR must identify exact version and evidence.
