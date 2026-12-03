# Security, Governance and Reliability — Master Architecture

**Status:** APPROVED DESIGN. **Provenance:** Newly authored integration, not imported Batch 05 original. **Implementation authorization:** None.

Security is a system property spanning identity, policy, approval, execution, data, providers, devices, supply chain, audit, recovery, and user experience. The default is deny when identity, scope, policy, approval, or audit integrity cannot be established.

## Trust zones
Human owner; trusted local runtime; isolated worker/tool process; local data stores; external model/provider; external integration; imported untrusted content. Every crossing has an explicit contract, data classification, authentication, authorization, and audit trail.

## Core controls
Least privilege; separation of duties; capability-based scope; explicit consent; short-lived credentials; immutable/append-only audit where feasible; secure defaults; privacy minimization; fail-closed behavior; recoverable operations; user-visible status.

## Governance lifecycle
Propose policy change → impact/threat analysis → independent review → explicit human approval → versioned policy release → tests → monitored activation → rollback capability. JARVIS Meta-Architecture cannot approve or activate its own governance changes.
