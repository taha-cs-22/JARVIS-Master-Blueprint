# Human Experience — Acceptance and Test Plan

**Status:** Test design only; no execution results claimed.

## Test categories
Identity/persona separation; Egyptian Arabic speech and code-switch; local wake/audio privacy; VAD/STT/TTS; interruption; approval semantics; Energy Core modes; adaptive presentation; desktop navigation; Idea Workspace; City projection; universal visual presentation; accessibility; notifications; low-resource behavior.

## Scenario catalogue
1. Wake phrase while idle; ensure no cloud audio before configured stage.
2. False wake from television/noise; measure false activation.
3. Mixed Arabic/English technical command; verify intent and parameters.
4. Incorrect STT transcript; user correction updates intent.
5. Barge-in during TTS; playback stops and active mission remains coherent.
6. Ambiguous "كمل" after multi-option proposal; ask clarification.
7. Explicit approval of exact work package; verify scope binding.
8. Target changes after approval; require renewed approval.
9. Hidden mode during runtime; no window opens automatically.
10. Close/reopen Desktop; attach to one runtime and preserve context.
11. "Show work"; open City projection for the relevant mission without executing.
12. Idea Workspace edits; version and compare proposals without dispatch.
13. City building with no telemetry; show conceptual/unavailable, not live.
14. Reduced-motion/high-contrast/screen-reader navigation.
15. Provider unavailable; use only permitted fallback and disclose limitation.
16. Low RAM/integrated GPU pressure; reduce visual/background load first.
17. Notification quiet hours; defer noncritical updates and retain critical policy.
18. Voice device disconnected; explain and offer accessible alternative.

## Resource tiers
- Tier A — constrained local device: modest CPU, integrated GPU, limited RAM/storage; core voice/runtime priority.
- Tier B — capable desktop: higher render detail and bounded parallelism after measurement.
- Tier C — distributed/accelerated: remote/accelerated workloads only when privacy, trust, network, and cost are approved.

## Human evaluation
Evaluate naturalness, clarity, trust, interruption quality, dialect accuracy, task completion, cognitive load, accessibility, and perceived control. Use consented sessions and minimal retention.

## Release gate
No experience release until critical workflows pass across supported input modes, approval semantics are correct, visual state is truthful, and resource fallback is demonstrated. Aesthetic approval cannot override security/accessibility failures.
