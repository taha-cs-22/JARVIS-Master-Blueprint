# Architecture Principles and Invariants

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

1. Human sovereignty: user intent and approval govern consequential actions.
2. Local-first: minimize data egress and cloud dependence.
3. Voice-first: natural conversation is primary interaction.
4. Single authority: one runtime and one policy/approval/audit control plane.
5. Least privilege: agents/tools receive only the exact required capability.
6. Explicit approval: plans and execution are separate.
7. Provenance: claims, artifacts, decisions, and actions trace to sources.
8. Reversibility: prefer staged, observable, recoverable changes.
9. Fail closed: missing/ambiguous authorization denies restricted action.
10. Separation of concerns: UI, intelligence, policy, execution, data, and visualization remain distinct.
11. Adapter isolation: vendor frameworks do not leak into domain contracts.
12. Resource awareness: protect user experience and system stability.
13. Accessibility: multiple equivalent paths for critical tasks.
14. Honest uncertainty: unknown, estimated, simulated, and measured are distinct.
15. Evolution without self-authorization: JARVIS may propose improvements but cannot approve or grant itself authority.

Any design trade-off that violates an invariant requires a documented ADR and explicit human decision. Security and human approval are hard constraints, not optional optimization criteria.
