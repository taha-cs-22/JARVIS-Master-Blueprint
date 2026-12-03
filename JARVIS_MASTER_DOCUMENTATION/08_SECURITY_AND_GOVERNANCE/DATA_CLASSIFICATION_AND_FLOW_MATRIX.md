# Data Classification and Flow Matrix

**Status:** APPROVED DESIGN baseline. **Implementation authorization:** None.

## 1. Classification
| Class | Examples | Default handling |
|---|---|---|
| PUBLIC | Public documentation and open references | May be shared subject to license/source policy |
| INTERNAL | JARVIS architecture, non-sensitive project metadata | Local by default; scoped sharing |
| PERSONAL | Preferences, goals, private project context | User-scoped; minimize external transfer |
| SENSITIVE_PERSONAL | Private correspondence, detailed personal records | Protected storage; explicit purpose and transfer review |
| SECRET | API keys, passwords, private keys, recovery codes | Secret store only; never model context/logs/docs |
| RESTRICTED_SECURITY | Incident evidence, host telemetry, vulnerability details | Quarantined protected evidence store; no ordinary repo upload |

## 2. Processing matrix
| Operation | Public | Internal | Personal | Sensitive | Secret | Restricted security |
|---|---|---|---|---|---|---|
| Local storage | Yes | Yes | Yes | Protected | Secret store only | Quarantine/protected store |
| Local model context | Yes | Yes | Policy | Explicit scope | Never | Explicit reviewed scope; minimize |
| Hosted model | Terms/license | Redact/minimize | Explicit provider approval | Normally deny unless explicit case review | Never | Deny by default |
| Logs/telemetry | Minimal | Redacted | Minimal metadata | No content by default | Never | Separate protected audit |
| Cross-device handoff | Yes | Scoped | Minimal scoped | Explicit scope | Never | Explicit restricted workflow |
| Export | Yes | User-selected | User-selected | Encryption and destination approval | Never | Separate protected export approval |
| Third-party connector | Source terms | Explicit grant | Explicit grant | Deny by default | Never | Deny by default |

## 3. Data-flow requirements
Every flow declares source, purpose, owner, sensitivity, destination, processor, region where relevant, retention, redaction, encryption, access policy, audit event and deletion behavior. No hidden secondary use. Provider fallback cannot widen data class.

## 4. Derived data
Embeddings, summaries, extracted entities, caches, indexes and model-generated inferences inherit or exceed source sensitivity. Derived data must retain source pointers and deletion/retention propagation rules. De-identification must be assessed, not assumed.

## 5. Secret handling
Secrets are injected only into narrowly scoped execution adapters and never placed in prompts, Markdown, Git, logs, screenshots, crash reports or ordinary artifacts. Secret access is audited without recording secret values.

## 6. Repository hygiene
The documentation repository may contain architecture, schemas and sanitized examples. It must not contain API keys, credentials, private personal records, host incident evidence, suspicious binaries or unredacted security telemetry.

## 7. Acceptance
Test data-class propagation, provider rejection, connector revocation, redaction, derived-index deletion, export encryption, secret scanning, and denial when classification is missing.
