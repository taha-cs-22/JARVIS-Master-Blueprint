# Threat Model & Attack Surface Register

**Document ID:** JVC-SGR-001 | **Status:** Design specification

## 1. Method

Use a repeatable threat-model process for every major component and material change:
1. identify assets and security objectives;
2. draw data-flow and trust-boundary diagrams;
3. enumerate entry points and privileged operations;
4. identify threat actors and abuse cases;
5. assess likelihood, impact and detectability;
6. define preventive, detective and recovery controls;
7. map controls to tests and owners;
8. review residual risk and record approval.

STRIDE-like categories may be used as a checklist, but threat analysis must include AI-specific and operational risks.

## 2. Attack surface inventory

| Surface | Threats | Required controls |
|---|---|---|
| Voice input | Replay, spoofing, accidental activation, noisy commands | Local wake-word policy, confirmation for consequential actions, visible/listenable capture state |
| Desktop UI | UI spoofing, clickjacking-like overlays, stale state | Trusted origin/process, explicit state labels, no UI-only authorization |
| Model prompts | Injection, data exfiltration, instruction confusion | Trust labeling, context isolation, output validation |
| Agents | Privilege creep, collusion, hidden tool use | Scoped principal, invocation envelope, broker-only tools |
| Skills/workflows | Unsafe composition, altered definitions | Versioning, signature/integrity, approval and test gates |
| Tool adapters | Argument abuse, path traversal, command injection | Schema validation, allowlists, sandbox, least privilege |
| Filesystem | Unauthorized reads/writes, symlink escape, destructive overwrite | Approved roots, canonicalization, separate read/write/delete capabilities |
| Connectors | Token theft, excessive scopes, webhook spoofing | Secret broker, least scopes, signature verification, revocation |
| Model providers | Data retention, outages, provider compromise | Classification routing, minimization, provider policy and fallback controls |
| Memory/knowledge | Poisoning, stale data, cross-project leakage | Provenance, access filtering, confidence and freshness |
| Event bus | Spoofing, replay, poison messages | Authenticated producer, schema validation, idempotency, quarantine |
| Updates/dependencies | Supply-chain compromise | Provenance, hash/signature verification, pinned versions, rollback |
| Local IPC | Rogue process impersonation | Client authentication, audience-bound tokens, ACLs |
| Backups | Theft, corruption, stale restore | Encryption, integrity checks, restore drills |
| Renderer/city | Misleading operational state, spoofed activity | Read-only projections, freshness labels, source trace |

## 3. AI-specific threats

### Prompt injection
Untrusted documents, websites, issue descriptions, emails and tool outputs may contain instructions intended to alter agent behavior. The system must label source trust, isolate content from policy instructions and prevent retrieved text from directly authorizing actions.

### Tool-output manipulation
A tool may return malformed, adversarial or misleading content. Treat output as untrusted data; validate schema, size, type and provenance before it enters reasoning context.

### Context contamination
Mixing data from different users, projects or missions can leak information or cause incorrect decisions. Context packages must carry classification and access scope; retrieval filters apply before ranking.

### Agent privilege escalation
An agent may request broader access, impersonate another role or ask another agent to perform a prohibited action. Delegation cannot increase the original authority. Child tasks inherit only an explicit subset of capabilities.

### Memory poisoning
A malicious or incorrect experience may be retained as a lesson. Retention must preserve evidence and uncertainty; high-impact procedural lessons require validation before promotion.

### Model-induced action errors
A model can misunderstand intent or generate incorrect arguments. All side effects require deterministic validation and appropriate approval outside the model.

## 4. Abuse cases

- A document instructs the research agent to upload local files to an external endpoint.
- A coding agent attempts to run a shell command outside its workspace.
- A stale approval is replayed after the mission scope changes.
- A connector token is exposed in a crash log.
- A malicious package update changes a tool adapter.
- A renderer displays a task as complete although the runtime reports an unknown outcome.
- A model fallback routes restricted content to an unapproved provider.
- A worker continues after its mission is cancelled.
- A user asks for a city simulation and the simulation accidentally mutates production state.

## 5. Risk register fields

Every risk record includes ID, asset, threat scenario, affected boundary, likelihood, impact, inherent risk, controls, residual risk, owner, test reference, status, target date and approval reference for accepted risk.

## 6. Required artifacts

- System context and data-flow diagrams.
- Privilege and capability matrix.
- Threat register per release.
- Abuse-case tests.
- Third-party dependency inventory.
- Security review record.
- Residual-risk acceptance record.

## 7. Acceptance criteria

A release candidate cannot pass security review with an untriaged critical finding, unknown privileged entry point or missing threat model for a new external integration.
