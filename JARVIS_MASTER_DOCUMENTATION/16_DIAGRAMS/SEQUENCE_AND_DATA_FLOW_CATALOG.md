# Sequence and Data-Flow Diagram Catalog

**Status:** Intended architecture. Diagrams are not implementation evidence.  
**Authority invariant:** Every consequential command passes identity, policy, approval, resource reservation, action gate and audit.

## 1. Voice to approved execution
```mermaid
sequenceDiagram
  participant U as User
  participant W as Wake/Audio
  participant V as Voice Client
  participant C as Conversation Runtime
  participant I as Intelligence
  participant P as Policy
  participant A as Approval Service
  participant X as Action Gate
  participant R as Resource Manager
  participant G as Agent/Tool Gateway
  U->>W: Wake phrase
  W->>V: Local wake accepted
  V->>C: Audio stream and device identity
  C->>I: Transcript, context and confidence
  I-->>U: Clarification or proposal
  U->>A: Explicit approval
  A->>P: Validate exact action/scope
  P-->>A: Policy decision
  A-->>X: Scoped approval record
  X->>P: Revalidate before execution
  X->>R: Reserve budget
  R-->>X: Reservation
  X->>G: Approved work package
  G-->>X: Result and evidence
  X->>X: Audit action and result
  X-->>C: Verified outcome
  C-->>U: Summary and unresolved items
```

## 2. Streaming interruption and cancellation
```mermaid
sequenceDiagram
  participant U as User
  participant C as Conversation Runtime
  participant M as Model Gateway
  participant T as TTS
  U->>C: Start request
  C->>M: Generate response
  M-->>C: Token/audio chunks
  C->>T: Speak chunks
  U->>C: Interrupt / stop
  C->>M: Cancel generation
  C->>T: Stop playback
  C->>C: Mark turn interrupted
  C-->>U: Resume listening
```
Cancellation must be propagated and acknowledged; it does not imply an already-started external action was rolled back.

## 3. Mission decomposition and delegation
```mermaid
flowchart TD
  A[User goal] --> B[Clarify scope]
  B --> C[Draft mission]
  C --> D[Dependency analysis]
  D --> E[Work package proposals]
  E --> F{Human approval}
  F -->|No| G[Revise or archive]
  F -->|Yes| H[Policy and budget check]
  H --> I[Scheduler dispatch]
  I --> J[Bounded agent execution]
  J --> K[Independent verification]
  K --> L[Human review]
  L --> M[Complete or revise]
```

## 4. Tool invocation and zero-trust boundary
```mermaid
sequenceDiagram
  participant A as Agent
  participant R as Runtime
  participant T as Tool Registry
  participant P as Policy
  participant V as Approval Verifier
  participant X as Action Gate
  participant S as Sandbox Adapter
  A->>R: Typed ToolIntent
  R->>T: Resolve exact tool/version
  T-->>R: Descriptor and schemas
  R->>P: Classify action, target, data
  P-->>R: Allow/deny/approval-required
  R->>V: Verify scoped approval if needed
  V-->>R: Valid/invalid
  R->>X: Authorized request
  X->>S: Execute isolated adapter
  S-->>X: Normalized result
  X->>X: Audit and reconcile side effects
  X-->>R: Result/evidence
  R-->>A: Structured output
```

## 5. Provider routing and fallback
```mermaid
flowchart TD
  A[Task request] --> B[Classify sensitivity and task]
  B --> C[Eligible provider set]
  C --> D[Score quality, latency, cost and availability]
  D --> E{Provider allowed for data class?}
  E -->|No| F[Reject route]
  E -->|Yes| G[Send minimized request]
  G --> H{Success?}
  H -->|Yes| I[Validate output]
  H -->|No| J[Check approved fallback]
  J --> K{Fallback preserves data policy?}
  K -->|No| L[Stop and report]
  K -->|Yes| M[Retry within budget]
  M --> I
```
Fallback cannot broaden data access or silently change privacy class.

## 6. Memory and knowledge retrieval
```mermaid
flowchart LR
  A[User/Agent query] --> B[Resolve principal and scope]
  B --> C[Filter allowed records]
  C --> D[Retrieve memory and graph candidates]
  D --> E[Check provenance and freshness]
  E --> F[Rank and assemble context]
  F --> G[Model response]
  G --> H[Claim/evidence verification]
  H --> I[Answer with citations and uncertainty]
```
Access filtering occurs before ranking. Retrieved content is untrusted data. Memory cannot authorize actions.

## 7. Data sovereignty export/deletion
```mermaid
sequenceDiagram
  participant U as User
  participant D as Data Rights Service
  participant I as Identity
  participant P as Policy
  participant S as Store/Index Inventory
  participant X as Export/Retention Worker
  U->>D: Request access/export/delete
  D->>I: Verify principal
  I-->>D: Verified identity
  D->>P: Resolve scope and restrictions
  P-->>D: Decision/approval requirements
  D->>S: Enumerate primary/derived/backup copies
  S-->>D: Inventory and retention constraints
  D->>X: Approved bounded job
  X-->>D: Results and integrity evidence
  D-->>U: Complete/partial/blocked receipt
```

## 8. Cross-device context handoff
```mermaid
sequenceDiagram
  participant R as Runtime
  participant D1 as Source Device
  participant G as Device Gateway
  participant D2 as Destination Device
  D1->>R: Request handoff
  R->>G: Validate destination trust
  G-->>R: Trust/capability result
  R->>R: Minimize task context
  R->>D2: Signed/validated context package
  D2-->>R: Receipt
  R->>R: Revalidate policy before action
```
Credentials and approval authority are never transferred.

## 9. Simulation branch and merge proposal
```mermaid
flowchart TD
  A[Observed source state] --> B[Immutable snapshot]
  B --> C[Create isolated branch]
  C --> D[Declare assumptions and parameters]
  D --> E[Run simulation]
  E --> F[Compare and assess uncertainty]
  F --> G[Semantic diff]
  G --> H{Human accepts proposal?}
  H -->|No| I[Archive branch]
  H -->|Yes| J[Create separate implementation work package]
  J --> K[Policy/approval/action gate]
```
Simulation results never write production state.

## 10. Capability lifecycle and migration
```mermaid
stateDiagram-v2
  [*] --> Proposed
  Proposed --> Designed
  Designed --> Reviewed
  Reviewed --> Approved
  Approved --> Constructing
  Constructing --> Active
  Active --> Degraded
  Degraded --> Active
  Active --> Paused
  Paused --> Active
  Active --> Retiring
  Retiring --> Archived
  Reviewed --> Rejected
  Degraded --> Retiring
```
Activation and consequential transitions require owner, compatibility, security, resource and approval gates.

## 11. Windows runtime startup and UI attach
```mermaid
sequenceDiagram
  participant OS as Windows Logon
  participant T as Scheduled Task
  participant R as JARVIS Runtime
  participant W as Wake Service
  participant UI as Desktop UI
  OS->>T: User logon
  T->>T: Accepted startup delay
  T->>R: Start per-user runtime
  R->>R: Acquire single-instance lock
  R->>R: Load config and recover state
  R->>W: Start local wake path
  Note over R,UI: Runtime does not auto-open UI
  UI->>R: User opens UI / reconnect
  R-->>UI: Attach to existing runtime state
```

## 12. Failure and recovery
```mermaid
flowchart TD
  A[Failure detected] --> B[Classify severity and scope]
  B --> C[Stop new dispatch]
  C --> D[Preserve evidence and state]
  D --> E[Check backup and dependency health]
  E --> F[Prepare recovery proposal]
  F --> G{Human approval required?}
  G -->|Yes| H[Wait for explicit approval]
  G -->|No| I[Execute within pre-approved safe policy]
  H --> I
  I --> J[Verify integrity and health]
  J --> K[Record outcome and lessons]
```

## 13. Common diagram rules
- Each diagram must identify authoritative state owner and trust boundaries.
- Every command path includes authorization and audit, even if omitted from a simplified diagram.
- Failure, cancellation, timeout, retry and recovery paths must be modeled for consequential workflows.
- Diagram arrows do not imply network access or permission.
- All diagrams describe intended design, not implementation evidence.
