# Event Envelope and Event Catalog

**Status:** APPROVED DESIGN — conceptual contract. **Implementation authorization:** None.

Event envelope: event ID/type/schema version; occurred-at/recorded-at; producer; user scope; aggregate ID/version; correlation and causation IDs; sensitivity; provenance; payload; integrity metadata.

Event categories: SessionStarted/Ended; WakeDetected; TranscriptFinalized; IntentClarified; ProposalCreated; ApprovalRequested/Granted/Denied/Expired/Revoked; MissionCreated/Updated; WorkPackageQueued/Started/Blocked/Completed/Failed/Cancelled; AgentAssigned/Unavailable; ToolInvoked/ResultRecorded; EvidenceCaptured; ClaimAssessed; MemoryUpdated; CapabilityLifecycleChanged; DeviceEnrolled/Revoked; ResourcePressureDetected; IncidentDeclared/Contained/Recovered; BackupCompleted/RestoreVerified.

Assume at-least-once delivery. Consumers are idempotent. Ordering is guaranteed only within a declared aggregate/partition. Events are immutable; corrections use superseding events. Commands and events are distinct.

Bound queues, retry with ceilings, dead-letter malformed/poison events, preserve correlation IDs, expose lag. Do not retry non-idempotent external writes without idempotency support.

Acceptance: schema compatibility, duplicate/out-of-order delivery, poison event, replay, retention, and audit correlation.
