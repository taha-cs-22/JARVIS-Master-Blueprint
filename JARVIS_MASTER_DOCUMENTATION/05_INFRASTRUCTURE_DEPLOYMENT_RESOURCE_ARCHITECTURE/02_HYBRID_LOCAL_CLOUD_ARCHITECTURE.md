# Hybrid Local / Cloud Architecture
**Document ID:** JAR-INF-HYBRID-003

## 1. Purpose
Define a hybrid architecture that uses local execution for privacy-sensitive and continuity-critical functions while allowing policy-approved hosted compute for workloads where it materially improves quality or capability.

## 2. Trust and data boundaries
Data classes must be assigned by the authoritative data-governance layer, not guessed by the model:
- **H0 Public:** intentionally public information.
- **H1 General:** non-sensitive operational context approved for external processing.
- **H2 Personal/Confidential:** private user or project information; default local unless an explicit policy and consent path allows a specific transfer.
- **H3 Restricted/Secrets:** credentials, tokens, private keys, protected security material; never sent to general model endpoints.
- **H4 Local-only:** information explicitly designated to remain on-device.

A provider's terms or encryption claim does not itself authorize data transfer. Data minimization, redaction, purpose limitation, and retention constraints apply before routing.

## 3. Hybrid topology
`Local Experience → Local Runtime → Policy & Data Classification → Model/Service Gateway → (Local Provider Adapter | Approved Cloud Provider Adapter)`

Cloud services MUST NOT call local tools directly. Any return path is untrusted input and passes schema validation, content screening, provenance capture, and policy checks before it can influence actions.

## 4. Workload placement
| Workload | Default placement | Cloud eligibility |
|---|---|---|
| Wake-word detection | local | no |
| Approval and policy enforcement | local authoritative | no replacement by cloud |
| Secret handling | local protected boundary | no |
| Local device control | local broker | no direct cloud access |
| Conversational inference | policy/model profile | only with approved data class |
| Deep research | hybrid | source and context filtering required |
| Large simulations | local or cloud sandbox | explicit resource, data, and cost approval |
| Memory persistence | authoritative local-first policy | sync only if explicitly configured |
| City rendering | local renderer | optional remote asset delivery, not remote authority |
| Backups | configured destination | encryption and user-approved scope required |

## 5. Normative requirements
- **HYB-REQ-001 MUST:** every egress request MUST include purpose, destination, provider, data class, minimized payload descriptor, user/mission context, and policy decision.
- **HYB-REQ-002 MUST:** H3 and H4 data MUST be blocked from external inference and telemetry.
- **HYB-REQ-003 MUST:** H2 data MUST remain local unless a specific, auditable policy permits a narrowly scoped transfer.
- **HYB-REQ-004 MUST:** cloud unavailability MUST NOT disable local policy, local wake word, or local emergency stop.
- **HYB-REQ-005 MUST:** provider responses MUST be treated as untrusted data.
- **HYB-REQ-006 MUST:** routing fallback MUST re-evaluate data eligibility; it cannot inherit approval blindly.
- **HYB-REQ-007 MUST:** token, monetary, concurrency, and time budgets MUST be enforced per mission and provider.
- **HYB-REQ-008 SHOULD:** user-facing explanations SHOULD identify when a cloud provider is being used for a task.
- **HYB-REQ-009 MAY:** approved workloads MAY use remote compute when the local resource governor reports insufficient headroom.

## 6. Provider routing contract
A routing decision contains: `request_id`, `task_class`, `quality_target`, `latency_deadline`, `data_class`, `allowed_regions`, `provider_allowlist`, `max_tokens`, `max_cost`, `max_retries`, `fallback_policy`, `approval_ref`, and `reason_code`.

The router ranks only providers already authorized for the data class and task. It may optimize quality, latency, cost, or availability within that eligible set. It MUST NOT weaken a privacy restriction to improve performance.

## 7. Offline behavior
When disconnected, the system marks cloud-only capabilities unavailable and queues only explicitly queueable, non-expiring work. It MUST NOT queue secrets or sensitive payloads for automatic later transmission. On reconnection, queued items are revalidated against current policy, consent, provider status, and expiry.

## 8. Failure modes
Provider timeout: bounded retry with jitter, then eligible alternative or honest failure. Provider refusal: do not route around safety restrictions. Network interruption: preserve local session and checkpoint eligible work. Region restriction: block provider. Unexpected provider retention/terms change: quarantine adapter pending review.

## 9. Security and observability
Use TLS with certificate validation, scoped credentials, request signing where supported, egress allowlists, redacted payload fingerprints, and provider-specific audit events. Record routing rationale without logging raw sensitive content.

## 10. Acceptance criteria
- **HYB-ACC-001:** automated tests prove H3/H4 never leave the device.
- **HYB-ACC-002:** every cloud call can be traced to a policy decision.
- **HYB-ACC-003:** provider fallback cannot bypass data-class checks.
- **HYB-ACC-004:** offline mode retains local wake-word and policy functions.
- **HYB-ACC-005:** reconnect does not auto-send expired or newly disallowed queued work.
- **HYB-ACC-006:** cost and token ceilings stop work deterministically.

## 11. Open decisions
Provider shortlist, region requirements, retention terms, local/cloud model quality, and sync strategy require separate reviews. “Hybrid” is a capability, not a blanket permission to upload user context.
