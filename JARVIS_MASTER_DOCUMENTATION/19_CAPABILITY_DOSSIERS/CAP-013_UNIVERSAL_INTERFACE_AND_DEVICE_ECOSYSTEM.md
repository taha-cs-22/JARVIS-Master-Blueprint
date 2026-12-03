# CAP-013 — Universal Interface and Device Ecosystem

**Status:** Approved design. **Implementation authorization:** None.  
**Owner:** Device and Interface Platform. **Dependencies:** Identity, context continuity, external relations, accessibility, policy and runtime.

## Mission
Allow JARVIS to be available across supported interfaces and trusted devices while preserving one coherent identity, one governed runtime authority and consistent user control.

## Interface surfaces
Desktop voice/presence; Compact Energy Core; Hidden background voice; Idea Workspace; City; contextual dashboards; mobile/secondary device surfaces where supported; accessible keyboard/text interfaces; approved external device integrations. Each surface is a client or projection, not a new authority.

## Device registry
Stable device ID, owner/principal, platform, capabilities, enrollment method, authentication keys, trust state, supported protocol/schema versions, data scope, last-seen time, revocation state and handoff support. Device discovery does not equal trust enrollment.

## Runtime ownership
One runtime owns durable mission/audio/scheduler state. Desktop and other UIs attach through authenticated IPC/API and reconnect after disconnection. A second interface must not start a competing runtime or duplicate an active mission.

## Context handoff
Handoff packages are minimal, versioned, integrity-protected and destination-bound. They do not transfer approval, credentials, permissions or trust. Destination revalidates identity and scope. Conflicts are versioned, not silently overwritten.

## Interaction continuity
Preserve active conversation, selected workspace, project references and approved mission status as permitted. Different devices may expose different capabilities; the UI must disclose unavailable controls rather than simulate them.

## Security and privacy
Pairing, authentication, encryption, device revocation, lost-device handling, least privilege and data minimization are required. Avoid exposing private notifications or context on shared displays. External device control is a consequential action subject to approval.

## Accessibility
Provide equivalent interaction through voice, keyboard, screen reader, captions and supported assistive devices. Preferences follow the user only where authorized and compatible.

## Acceptance
Trusted enrollment, revocation, authenticated reconnect, no duplicate runtime, safe handoff, no authority transfer, device capability negotiation, privacy controls and accessibility parity.
