# Non-Functional Requirements

**Status:** APPROVED DESIGN BASELINE. **Implementation authorization:** None.

## Privacy and security
NFR-SEC-01 Local-first defaults and deny-by-default egress.  
NFR-SEC-02 Least privilege, scoped approvals, audit, and fail-closed controls.  
NFR-SEC-03 Secrets never enter source, prompts, or logs unnecessarily.  
NFR-SEC-04 Sensitive data is encrypted at rest/in transit where applicable.  
NFR-SEC-05 External content is untrusted and cannot change authority.

## Performance and resource use
NFR-PERF-01 Voice and runtime responsiveness take priority over visuals/background work.  
NFR-PERF-02 Concurrency, memory, disk, network, tokens, and costs are budgeted.  
NFR-PERF-03 Degrade gracefully on integrated graphics and low RAM.  
NFR-PERF-04 Heavy local inference is optional and requires benchmark evidence.

## Reliability and recovery
NFR-REL-01 One runtime owner; UI reconnect must not duplicate state.  
NFR-REL-02 Durable mission state and idempotent event processing.  
NFR-REL-03 Backups and restore are tested, not merely configured.  
NFR-REL-04 Cancellation and partial failure are explicit and recoverable.

## Usability and accessibility
NFR-UX-01 Voice-first natural interaction.  
NFR-UX-02 Keyboard, screen reader, captions, high contrast, reduced motion, and scalable UI.  
NFR-UX-03 No information solely encoded by color or sound.  
NFR-UX-04 User override and clear status/provenance.

## Maintainability and compatibility
NFR-MAINT-01 Modular boundaries and adapter contracts.  
NFR-MAINT-02 Versioned schemas and migration paths.  
NFR-MAINT-03 Reproducible build/test process and documented dependencies.  
NFR-MAINT-04 Every capability has lifecycle owner and acceptance criteria.

Numeric targets must be established by measurement on a named hardware profile; do not invent latency or resource guarantees.
