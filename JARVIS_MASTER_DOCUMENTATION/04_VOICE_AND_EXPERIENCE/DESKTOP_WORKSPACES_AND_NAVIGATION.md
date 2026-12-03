# Desktop Workspaces and Navigation

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

## Workspace model
Conversation is the persistent home surface. City is the spatial work map. Idea Workspace is a temporary collaborative design surface. Task/building dashboards are contextual views. Settings, approvals, diagnostics, and memory inspection are utility surfaces—not a text-heavy command center during ordinary conversation.

## Navigation
Voice command, keyboard shortcut, compact Core interaction, or explicit menu can navigate. Navigation preserves session context and returns to the previous view. "Show work" opens City at the relevant active mission/building where resolvable.

## Runtime independence
Desktop window lifecycle is independent from runtime lifecycle. Closing the window does not stop the background runtime. Opening the UI attaches to the existing runtime; it must not start a duplicate session owner.

## User control
The user can hide the UI, switch modes, pin Compact, open a task dashboard, or return to conversation. Hidden remains hidden until the user explicitly requests a visible mode.

## Acceptance
Window close/reopen, runtime attach, multiple-window prevention, context preservation, keyboard/voice navigation, and no-auto-open tests.
