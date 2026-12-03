# Tool Registry and Execution Adapter Contract

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

## Tool descriptor
Tool ID/version; purpose; owner; input/output schema; allowed principals/roles; permission class; data classes; side-effect class; network endpoints; resource estimate; timeout; idempotency; cancellation; audit requirements; license; health; lifecycle.

## Invocation
Agent proposes typed ToolIntent → runtime resolves registered tool/version → policy classifies action and target → approval verifier checks scope → resource budget reserves → adapter validates parameters and scope → tool executes in isolated context → result is normalized → evidence/audit emitted.

## Side-effect classes
Read-only; local reversible write; external reversible write; privileged system change; irreversible/destructive action. Higher classes require stricter approvals and may be prohibited by policy.

## Adapter requirements
Validate input; reject unknown fields where security-sensitive; enforce timeouts and output limits; redact secrets; avoid shell interpolation; provide idempotency where possible; expose cancellation; normalize errors; preserve correlation ID.

## Registry governance
Unknown tools are unavailable by default. Tool discovery never enables execution. Version changes require compatibility and security review. Disablement stops new invocations and reconciles active work.

## Acceptance
Unauthorized tool denial, parameter validation, prompt-injection resilience, timeout, cancellation, output cap, secret redaction, and audit completeness.
