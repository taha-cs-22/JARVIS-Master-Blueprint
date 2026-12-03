# CAP-026 — Universal Accessibility

**Status:** APPROVED DESIGN. **Implementation authorization:** None. **Primary owner:** Experience/Accessibility.

## Purpose
Ensure every critical JARVIS workflow has accessible alternatives across visual, voice, keyboard, assistive technology and device constraints.

## Interfaces
Consumes user accessibility profile, device capabilities, UI state and interaction events. Produces adapted presentation, captions, focus order, nonvisual semantics, reduced motion and alternative navigation.

## Requirements
Keyboard navigation; screen-reader semantics; captions/transcripts; scalable text; contrast; reduced motion; non-color state cues; voice alternatives; error announcements; accessible approval details; non-spatial City navigation.

## Governance
Accessibility preferences are user-controlled and persist according to explicit settings. Adaptive visual presentation must respect reduced motion and contrast. No critical approval or privacy flow may be visual-only.

## Resource model
Low-effects mode, caption latency, text scaling, CPU/GPU cost and alternate rendering path. Accessibility must remain available under resource pressure.

## Failures
Assistive API unavailable → provide alternate; inaccessible state → block release gate; caption uncertainty → label; device mismatch → offer supported path.

## Acceptance
WCAG-informed review, keyboard-only test, screen-reader test, reduced-motion test, captions, high contrast, zoom/scaling, and critical-flow parity.
