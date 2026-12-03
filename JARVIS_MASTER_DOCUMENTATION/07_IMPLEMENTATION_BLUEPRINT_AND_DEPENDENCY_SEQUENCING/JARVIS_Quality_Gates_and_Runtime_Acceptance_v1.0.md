# Quality Gates & Runtime Acceptance

**Document ID:** JARVIS-QA-003\
**Version:** 1.0\
**Status:** Proposed verification standard\
**Date:** 2026-12-02

## 1. Evidence hierarchy

1. Reproducible end-to-end operation on the target environment.
2. Integration tests exercising real component boundaries.
3. Component and unit tests.
4. Static analysis, compilation, and documentation review.

Lower-level evidence supports but cannot replace higher-level
acceptance.

## 2. Runtime lifecycle acceptance

For Windows background runtime:
- Startup occurs at the approved user-session boundary.
- No desktop window appears automatically unless separately approved.
- Runtime health is observable.
- Repeated login/start attempts do not create duplicate instances.
- UI close leaves runtime operational.
- UI reopen reconnects to the existing runtime.
- Runtime crash triggers bounded restart behavior.
- Restart loops stop after configured limits and surface actionable diagnostics.
- Logout and shutdown follow documented lifecycle semantics.
- No orphan process, deadlock, unbounded queue, or leaked handle remains.

## 3. Test matrix

| Scenario | Evidence required | Pass condition |
|---|---|---|
| Clean user login | Task/service readback and process trace | Runtime starts once, UI stays closed |
| Reboot | Reboot record and post-boot health | Runtime returns within defined target |
| Open UI | UI/runtime correlation logs | UI attaches to existing runtime |
| Close UI | Process and health observation | Runtime remains healthy |
| Reopen UI | Session continuity evidence | No duplicate runtime or lost state |
| Controlled runtime crash | Crash marker and supervisor trace | Bounded recovery succeeds |
| Repeated crash | Retry timeline | Backoff and retry cap work |
| Logout | Session/process evidence | Behavior matches chosen architecture |
| Shutdown | Event and process evidence | Graceful termination, no orphan |
| Resource load | CPU/RAM samples under representative load | Within approved budget or degrades gracefully |

## 4. Voice acceptance

- Measure wake-word false accept and false reject.
- Measure end-to-end latency.
- Evaluate Egyptian Arabic transcription with representative speakers
  and environments.
- Test barge-in, interruption, silence, noise, and recovery.
- Confirm raw audio handling and retention policy.
- Verify that wake-word detection never constitutes authorization.

## 5. Adaptive Visual Presence acceptance

- Energy Core, Holographic Avatar, and Hybrid render correctly.
- Adaptive selection uses context and resource signals.
- Manual override takes precedence.
- Transitions are smooth and cancellable.
- Immersive, Compact, and Hidden interaction modes remain intact.
- Hidden mode never unexpectedly exposes a visual window.
- Presentation changes do not change identity, persona, voice, memory,
  permissions, or runtime state.
- Low-resource fallback preserves interaction responsiveness.

## 6. Agent and governance acceptance

- No agent can approve its own plan.
- Reviewer consensus cannot start execution.
- Expired, revoked, superseded, or scope-mismatched approvals are rejected.
- Every consequential action has a traceable authorization decision.
- Tool failures and partial execution are reported.
- Human cancellation is honored.

## 7. Release evidence bundle

Each release candidate should include:
- source revision and build identity;
- environment and configuration summary;
- test plan and actual results;
- logs and timestamps;
- resource measurements;
- known defects and accepted limitations;
- data backup and rollback instructions;
- explicit human acceptance record.

## 8. Stop conditions

Stop and request review if testing reveals data loss, privilege
escalation, policy bypass, uncontrolled external effects, repeated crash
loops, unexplained network egress, or an irreversible change outside
the approved scope.
