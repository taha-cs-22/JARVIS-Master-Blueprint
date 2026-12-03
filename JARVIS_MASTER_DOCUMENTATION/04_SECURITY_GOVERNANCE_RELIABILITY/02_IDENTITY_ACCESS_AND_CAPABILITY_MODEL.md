# Identity, Access & Capability Model

**Document ID:** JVC-SGR-002 | **Status:** Design specification

## 1. Purpose

Establish a consistent identity for every actor and enforce least privilege across local and remote execution. Role names are descriptive; capability grants are explicit and scoped.

## 2. Principal types

- Human user principal.
- Agent principal, unique per agent identity/version or invocation policy.
- Service principal for internal services.
- Worker principal for an execution instance.
- Device principal for trusted devices.
- Connector principal for external integration identities.

A process is not automatically trusted because it runs on the user's computer.

## 3. Identity lifecycle

`Provisioned → Active → Suspended → Revoked → Retired`

Every transition records actor, reason, time and audit reference. Revocation invalidates active sessions and prevents new invocations. Retired identities remain referentially available for historical audit without retaining usable credentials.

## 4. Capability model

A capability is a tuple:
`subject + action + resource + scope + conditions + expiry`

Examples:
- read files beneath an approved project root;
- create a draft artifact in a designated output folder;
- invoke a named research connector with read-only scope;
- run a specific test command inside an isolated workspace.

Avoid broad grants such as “full computer access” or “all tools”.

## 5. Authorization decision

Policy evaluates:
- authenticated principal and session;
- requested operation;
- target resource and ownership;
- mission/task scope;
- data classification;
- environment and risk;
- approval reference;
- time and expiry;
- device/runtime health;
- current policy version.

A decision returns allow, deny or require-approval, plus reason codes, obligations, policy version and expiry. Unknown or incomplete context must not be treated as allow.

## 6. Delegation

A parent agent may delegate work only if:
- the parent has authority to perform the delegated task;
- the child receives a subset of parent capabilities;
- resource and time budgets are bounded;
- the delegation is linked to the mission;
- the child cannot re-delegate unless explicitly permitted;
- revocation propagates to descendants.

No agent may elevate itself by claiming a higher role or by asking another agent to proxy a prohibited action.

## 7. Session security

Sessions require unique IDs, expiry, revocation and audience binding. Privileged operations may require re-authentication or fresh human confirmation. Do not place bearer credentials in model context or ordinary logs.

## 8. Local and remote workers

Remote workers authenticate as distinct principals and receive only task-specific input and short-lived capability tokens. They must not receive the user's full local profile, unrelated files or long-lived connector credentials.

## 9. Permission review

Provide a user-readable view of:
- principal;
- granted capabilities;
- scope and expiry;
- last use;
- approving authority;
- current status;
- revocation action.

Unused or stale capabilities should be candidates for removal, subject to user approval and operational safety.

## 10. Acceptance criteria

- Every invocation has an authenticated principal.
- Child agents cannot exceed parent authority.
- Revocation prevents new work and cancels/reconciles eligible in-flight work.
- Resource scope and action scope are independently enforced.
- No model output can manufacture an identity or capability.
