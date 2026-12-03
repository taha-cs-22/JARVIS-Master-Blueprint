# Sequence and Data-Flow Diagram Catalog

**Status:** Intended architecture. Diagrams are not implementation evidence.

## Voice to approved execution
```mermaid
sequenceDiagram
  participant U as User
  participant V as Voice Client
  participant C as Conversation Runtime
  participant I as Intelligence
  participant P as Policy
  participant A as Approval Service
  participant X as Action Gate
  participant W as Worker
  U->>V: Natural speech
  V->>C: Transcript and confidence
  C->>I: Context and intent
  I-->>U: Clarification or proposal
  U->>A: Explicit approval
  A->>P: Validate exact scope
  P-->>A: Policy decision
  A-->>X: Scoped approval record
  X->>P: Revalidate at execution
  X->>W: Approved work package
  W-->>X: Result and evidence
  X-->>C: Audited outcome
  C-->>U: Review and next steps
```

## Evidence and knowledge flow
```mermaid
flowchart LR
  S[Permitted Source] --> E[Evidence Capture]
  E --> H[Hash and Provenance]
  H --> C[Atomic Claim]
  C --> V[Verification Assessment]
  V --> K[Knowledge Record]
  K --> R[Access-filtered Retrieval]
```

## Cross-device handoff
```mermaid
sequenceDiagram
  participant R as Runtime
  participant D1 as Source Device
  participant G as Device Gateway
  participant D2 as Destination Device
  D1->>R: Request handoff
  R->>G: Validate destination trust
  G-->>R: Trust and capability result
  R->>D2: Minimal scoped context package
  D2-->>R: Receipt acknowledgment
  R->>R: Revalidate policy before any action
```

## Cancellation
```mermaid
flowchart TD
  A[Cancel requested] --> B[Stop new dispatch]
  B --> C[Signal active workers]
  C --> D[Collect cooperative stop results]
  D --> E[Reconcile partial artifacts]
  E --> F[Audit cancellation and residual activity]
  F --> G[Report final state to user]
```

Every flow preserves policy, explicit approval, resource budgets, and audit. UI or visualization cannot bypass the action gate.
