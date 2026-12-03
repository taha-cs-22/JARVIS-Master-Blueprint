# Target Architecture and Adapter Boundaries — Phase 07

**Status:** Target design. **Technology selection:** Open unless recorded in an accepted ADR. **Implementation authorization:** None.

## 1. Core rule
Core JARVIS domain models and governance contracts are vendor-neutral. External libraries, providers, databases and agent frameworks are adapters. No vendor-specific object may become the authority for identity, approval, mission state, memory policy or audit.

## 2. Adapter families
- STT/TTS and wake-word adapters.
- Model/inference provider adapters.
- Memory backend adapter (Hindsight client boundary).
- Relational/object/vector/search storage adapters.
- Agent runtime and worker isolation adapters.
- Tool/MCP/connector adapters.
- Desktop/OS/device adapters.
- Visualization/rendering adapters.

## 3. Common adapter contract
Stable ID/version; capability declaration; typed input/output schemas; authenticated principal; permitted operations; data classification; network destinations; side-effect declaration; timeout; cancellation; idempotency; retry policy; resource budget; normalized errors; telemetry/audit correlation; compatibility range; health; conformance tests; fallback and rollback.

## 4. Authority boundary
Adapter can perform only the operations granted by the central action gate. It cannot issue approvals, grant scopes, alter policy, suppress audit or silently reroute data. Provider fallback must be preconfigured and equivalent in privacy/cost; otherwise stop and disclose.

## 5. Data boundary
Before adapter invocation, classify data, minimize fields, redact secrets, validate destination and purpose, and verify user/provider settings. Record what left the local boundary. Returned content is untrusted and must be validated.

## 6. Runtime topology
Prefer one supervised local runtime with modular service boundaries. Separate UI lifecycle from runtime. Use authenticated local IPC and typed events. Add process/service separation only when measured reliability, isolation or scaling requirements justify it.

## 7. Acceptance
Contract conformance, mock-backed deterministic tests, timeout/cancellation, data egress verification, permission denial, compatibility and adapter substitution must pass before adoption.
