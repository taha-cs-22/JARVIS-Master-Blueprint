# CAP-026 — Universal Accessibility

**Status:** Approved design. **Implementation authorization:** None.  
**Owner:** Experience and Accessibility. **Dependencies:** Voice, visual engine, device ecosystem and testing.

## Mission
Ensure that core JARVIS capabilities are usable across different abilities, input/output preferences, environments and resource constraints. Accessibility is a system-wide requirement, not a separate optional mode.

## Interaction requirements
Voice and non-voice alternatives; keyboard navigation; logical focus order; screen-reader semantics; captions and transcripts; scalable text; high contrast; reduced motion; non-color status cues; adjustable audio speed/volume; clear focus/selection; error recovery; and accessible approval dialogs.

## Multimodal parity
Essential tasks must not require color perception, precise pointer movement, hearing, speech, animation or spatial navigation alone. City functions need structured lists/search alternatives. Voice actions need accessible visual/text confirmation. Hidden mode must preserve user-configured accessible notifications.

## Adaptive behavior
User-selected accessibility preferences override automatic presentation selection. Resource adaptation must preserve clarity and status semantics. The system must not infer disability or change settings without consent.

## Testing
Include automated semantic checks and human testing with assistive technologies and representative users. Evaluate voice recognition across dialect/accent/noise without treating one speaker as the standard. Test reduced-motion and high-contrast modes across all visibility forms.

## Acceptance
Keyboard/screen-reader coverage for core flows; captions; reduced motion; high contrast; no color-only critical state; non-spatial City alternative; accessible approvals; and user-controlled preferences.
