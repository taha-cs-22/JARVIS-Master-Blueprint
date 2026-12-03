# Privacy, Data Protection & Retention Governance

**Document ID:** JVC-SGR-006 | **Status:** Design specification

## 1. Purpose

Define privacy controls across capture, processing, storage, retrieval, sharing, export and deletion. Local-first is a preference and architectural option, not a claim that all processing is automatically private.

## 2. Data minimization

Collect only what a capability needs. Prefer references to copying full content. Avoid retaining raw audio, full prompts, tool output or diagnostic content unless there is a clear purpose, policy basis and retention period.

## 3. Processing-location policy

Each data classification maps to allowed processing locations:
- local-only;
- approved hosted providers;
- named connector/service;
- prohibited external processing.

The policy must be checked before sending data, not after. Model fallback must preserve the same restrictions.

## 4. Voice privacy

- Wake-word detection is local.
- Audio capture state must be visible or otherwise clearly signaled.
- Raw audio buffers should be short-lived by default.
- Recording retention must be separately configurable and disclosed.
- Voice transcripts follow conversation-data classification.
- No voice capture should be inferred from the visual Energy Core alone; the actual microphone state is authoritative.

## 5. Data subject and user controls

Provide mechanisms to inspect, correct, export and delete eligible personal data and memories. Explain where deletion is constrained by audit or legal retention. User-facing controls must report the actual scope completed and any residual copies or backup expiry.

## 6. Retention schedule

Every data class requires:
- purpose;
- owner;
- default retention;
- user override range where appropriate;
- legal/operational exception;
- deletion method;
- backup expiry behavior;
- derived-index cleanup;
- audit evidence of completion.

Exact periods are TBD and require product, legal and security review.

## 7. Encryption

Use encryption in transit for network communications and encryption at rest for sensitive stores/backups where feasible. Key lifecycle, recovery and rotation must be documented. Encryption does not replace access control or endpoint protection.

## 8. Data export and sharing

Before export, show included data classes, destinations, format, estimated size and sensitive fields. External sharing requires a connector capability and approval appropriate to risk. Do not silently upload diagnostics or memory.

## 9. Privacy-preserving telemetry

Default telemetry is local and minimized. Any external telemetry requires explicit opt-in, purpose disclosure, redaction and a retention policy. Product analytics consent is separate from permission to process user files for a task.

## 10. Acceptance criteria

- Data classification is enforced before provider routing.
- Raw audio retention is off or minimized by default.
- User can understand and control retention.
- Deletion covers active indexes and caches within defined guarantees.
- External export is visible and governed.
