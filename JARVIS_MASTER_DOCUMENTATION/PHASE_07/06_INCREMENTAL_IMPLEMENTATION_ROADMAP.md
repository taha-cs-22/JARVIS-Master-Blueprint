# Incremental Implementation Roadmap

**Status:** Proposed sequence; implementation authorization required separately.

1. Read-only repository/license/security assessment.
2. Document stable JARVIS contracts and candidate adapter seams.
3. Create deterministic mock adapters and conformance tests.
4. Run isolated comparative prototypes only after approval.
5. Evaluate quality, latency, reliability, privacy, resource cost, and maintenance.
6. Select one candidate or reject all; record ADR and rollback.
7. Integrate incrementally behind feature flags and bounded permissions.
8. Validate end-to-end and preserve a native fallback.

Do not parallelize multiple competing voice stacks or memory backends on the constrained target machine. Avoid dependency churn before P3 safety/acceptance gates are resolved.
