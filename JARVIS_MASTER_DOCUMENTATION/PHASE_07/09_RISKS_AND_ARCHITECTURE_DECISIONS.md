# Risks and Architecture Decisions — Phase 07

**Status:** Preliminary risk register and decision workflow. **Implementation authorization:** None.

## 1. Principal risks
- **Authority drift:** external framework or agent bypasses Suggest/approval. Mitigation: central action gate and adversarial tests.
- **Duplicate runtime ownership:** UI/framework spawns second scheduler/audio/memory state. Mitigation: singleton runtime and attach-only clients.
- **Memory fragmentation:** multiple memory systems conflict. Mitigation: one JARVIS memory contract and Hindsight adapter.
- **Data egress:** hidden provider/connector transfer. Mitigation: per-adapter data-flow and destination policy.
- **Prompt injection:** retrieved content directs tools. Mitigation: untrusted-data boundary and tool allowlists.
- **Resource exhaustion:** too many agents/models/3D assets. Mitigation: measured budgets, bounded concurrency, progressive rendering.
- **Dependency/supply-chain compromise:** unreviewed package/install script. Mitigation: exact-version/license/advisory review and isolation.
- **Windows incompatibility:** framework assumes Linux/GPU/container. Mitigation: target-device benchmark.
- **Vendor lock-in:** core logic depends on provider types. Mitigation: typed adapters and exit plan.
- **False completion:** generated success claim without verification. Mitigation: acceptance evidence and independent reviewer.

## 2. Decision record fields
ADR ID, status, context, decision, alternatives, constraints, consequences, security/privacy/resource impact, migration, rollback, evidence, owner, approver and revisit conditions.

## 3. Decision rules
No candidate is adopted based on popularity or demo. Unknown license/security/privacy is a blocker. No paid provider or cloud service without explicit approval. No architecture change that alters locked identity, autonomy, visibility modes, approval or City authority without user decision.

## 4. Current open decisions
Realtime voice framework; STT/TTS; model/provider roster; production memory backend; vector database; device trust root; City renderer; target-hardware baseline; and optional speaker recognition (not approved). Refer to Open Decisions Register.

## 5. Risk acceptance
Residual risk must have owner, rationale, evidence, expiry/review trigger and human acceptance. Agent consensus is not risk acceptance.
