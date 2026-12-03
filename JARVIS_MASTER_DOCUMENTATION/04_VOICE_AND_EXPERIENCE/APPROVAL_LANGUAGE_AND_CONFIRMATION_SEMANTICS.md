# Approval Language and Confirmation Semantics

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

## Intent classes
Informational answer; research; analysis; recommendation; preparation/drafting; visualization/inspection; delegation; execution; external write; privileged system action; irreversible/destructive action.

## Approval levels
- **Acknowledgment:** indicates the user heard the proposal; not approval.
- **Preference:** selects an option or style; not permission to execute.
- **Plan acceptance:** accepts the proposed plan conceptually; execution still requires an explicit scope-bound approval if work is consequential.
- **Scoped approval:** confirms exact action, target, data, tools, resource ceiling, and validity.
- **Standing preference:** may guide future low-risk behavior only within an explicitly configured policy; never grants broad execution authority.
- **Revocation:** withdraws a prior approval before or during execution where supported.

## Natural-language interpretation
Words such as "تمام", "ماشي", "حلو", "كمل", "اعمل كده" depend on context. The system must not infer approval when the preceding proposal contains multiple options, unclear targets, external effects, or materially different scopes. It should summarize the exact action and ask one concise confirmation.

## Approval record binding
Principal; requester; action; target; operation; inputs; data destinations; tools; exclusions; budget; expiry; policy version; audit ID. Any material mismatch invalidates approval.

## After approval
Revalidate at execution time. If target, action, data, cost, side effects, environment, or permissions change, pause and request renewed approval. An approved plan does not authorize unlisted actions.

## Acceptance
Test acknowledgments vs approvals, multi-option proposals, ambiguous references, scope changes, expired/revoked approvals, cancellation, and voice recognition uncertainty.
