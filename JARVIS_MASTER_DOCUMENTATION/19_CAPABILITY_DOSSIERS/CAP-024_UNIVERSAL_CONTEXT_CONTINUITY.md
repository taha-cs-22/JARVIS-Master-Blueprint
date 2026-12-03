# CAP-024 — Universal Context Continuity

**Status:** Approved design scope. **Implementation authorization:** None.  
**Owner:** Runtime and Experience, jointly governed by Identity/Data Protection.

## Mission
Allow a user to move between trusted devices, UI modes, conversations, projects and missions without losing the relevant thread, while preventing ambient memory leakage, duplicate runtime ownership, or accidental transfer of authority.

## Context layers
- Conversation context: current topic, references, unresolved questions, user corrections and concise summary.
- Workspace context: selected project/idea, artifact versions, view state and navigation location.
- Mission context: approved objective, scope, dependencies, status, agent assignments, budget and acceptance evidence.
- Runtime context: session identity, active process owner, audio/device state and reconnect token.
- User preference context: permitted stable preferences and accessibility settings.
- Knowledge context: linked evidence and source references, not copied unverified claims.

Each layer has independent retention, sensitivity, access and synchronization policy. Context packages must include only what the destination needs.

## Handoff package
A package records unique handoff ID, source session/device, destination principal/device, context-layer selection, schema version, creation/expiry time, content hash/signature, source references, sensitivity, user intent, and revocation state. Large artifacts should be referenced rather than copied when access permits.

## Handoff lifecycle
User requests transfer → authenticate source and destination → determine minimal context → classify/redact → create signed package → transfer through approved channel → validate integrity/expiry → destination rechecks identity and policy → restore read-only context → user resumes → issue receipt. Execution remains blocked until ordinary authorization is independently evaluated.

## Authority invariants
A handoff never transfers approval, credentials, tool permissions, trust level, or agent authority. A mission may resume only within its existing approved scope and current policy. Materially changed environment, expired approval, changed data classification, revoked device, or changed scope forces revalidation. Device continuity does not imply device trust.

## Runtime ownership
The Desktop UI attaches to the existing runtime and reconnects after UI restart. It must not spawn a second runtime authority or duplicate mission/audio state. If the runtime is unavailable, the UI may show a safe recovery state; it must not silently create a competing owner.

## Conflict and synchronization
Concurrent edits use explicit versioning and conflict records. No last-write-wins for consequential changes. Preserve both branches, identify changed fields and authors, and ask for resolution where merge is not deterministic. Offline changes remain pending and visibly unsynchronized until accepted.

## Privacy and threat model
Threats include stolen devices, replayed handoffs, cross-user leakage, malicious deep links, stale cached context, approval replay and excessive context export. Controls include device binding, short expiry, nonce/replay protection, encryption, minimum disclosure, revocation, destination authorization, audit and explicit user selection of context scope.

## Failure behavior
Untrusted destination → deny. Expired/replayed package → reject. Signature/hash mismatch → quarantine. Stale context → refresh. Concurrent conflict → preserve both. Network failure → retain source state and report incomplete transfer. Runtime owner ambiguity → stop handoff.

## Acceptance
Resume across supported devices without duplicate runtime; preserve conversation/project references; minimal data disclosure; expiry/revocation/replay protection; no approval transfer; safe offline/conflict behavior; accessibility parity; auditable handoff receipts.
