# Verification and Acceptance Matrix — Phase 07

**Status:** Normative verification plan. **Implementation authorization:** None.

## 1. Requirement classes and evidence
Map each requirement to one or more tests and evidence artifacts. Separate design review, static verification, unit, contract, integration, end-to-end, security, privacy, accessibility, performance, recovery and human acceptance.

## 2. Critical end-to-end journeys
- Voice → clarify → Idea Workspace → proposal snapshot → approval → work packages → governed execution → independent verification → truthful report.
- Local wake → active utterance capture → STT → intent → response/TTS → barge-in → cancellation/recovery.
- UI close/restart → runtime remains owner → reconnect → restore safe workspace context without duplicate missions.
- “Show work” → City projection → resolve building/mission → read model with provenance/freshness → action request routed through policy.
- Context handoff → authenticate device → minimize package → verify integrity/expiry → restore read-only context → reauthorize any action.

## 3. Negative/adversarial tests
Ambiguous approval language; stale approval; changed proposal hash; cross-project access; prompt injection in documents/tools; agent scope escalation; secret leakage; external provider fallback; connector revocation; replayed handoff; corrupted audit; missing policy service; duplicate runtime; resource exhaustion; stale City data; false completion; and deletion with outstanding backups.

## 4. Voice benchmarks
Use consented Egyptian Arabic corpus with technical code-switch, names, IDs, paths, numbers, noisy environments, interruptions and long-form dictation. Record WER/CER, semantic preservation, latency percentiles, false wake, barge-in and resource use.

## 5. Target-hardware tests
Measure CPU, peak RAM, disk, GPU where present, startup, idle overhead, frame time, worker concurrency, provider usage and thermal/power impact. Verify Low/Balanced/High rendering and safe degraded mode.

## 6. Result record
Build/commit, OS/hardware, config, test command/selection, fixture versions/hashes, pass/fail/skip/blocked/flaky, evidence, limitations, reviewer and acceptance status. Do not call a selected test subset “full suite”.

## 7. Acceptance
Critical negative tests must pass. Unknown, skipped or blocked tests remain open. No acceptance without reproducible evidence and explicit human decision.
