# Target Architecture and Adapter Boundaries

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

External components connect through narrow adapters: Voice Adapter; Wake Adapter; STT/TTS Adapter; Model Provider Adapter; Memory Backend Adapter; Agent Runtime Adapter; Tool Adapter; External Integration Adapter; Vector Index Adapter.

Every adapter defines typed input/output, identity, scope, data class, timeout, cancellation, retries, error mapping, telemetry, audit correlation, version compatibility, and conformance tests.

Core JARVIS contracts remain authoritative. Vendor types must not leak through domain models. Adapter failure cannot bypass policy or trigger silent fallback to a provider with broader data access. Mock implementations support deterministic tests.
