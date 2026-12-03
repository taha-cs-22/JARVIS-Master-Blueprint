# Secrets, Credentials & Software Supply Chain Security

**Document ID:** JVC-SGR-005 | **Status:** Design specification

## 1. Purpose

Protect credentials and the integrity of the software and model/tool dependencies that JARVIS relies upon.

## 2. Secret classes

API keys, OAuth refresh/access tokens, passwords, signing keys, encryption keys, local IPC credentials, webhook secrets and recovery codes. Secret values must never be stored in ordinary project configuration, prompts, memory, logs, crash reports or screenshots.

## 3. Secret broker

Services request a secret by reference and purpose. The broker verifies principal, scope, provider, environment and expiry before returning a short-lived handle or controlled access. Prefer OS-protected storage where supported and validated. The exact Windows mechanism remains an implementation decision.

## 4. Credential lifecycle

`Requested → Issued → Stored → Accessed → Rotated → Revoked → Destroyed`

Track owner, provider, scopes, creation/expiry, last use and rotation status without exposing the value. Revocation must invalidate future access and trigger connector health degradation.

## 5. OAuth and connector safety

- Request minimum scopes.
- Separate read and write scopes.
- Use state/nonce protections where applicable.
- Validate redirect and callback origins.
- Verify webhook signatures and replay windows.
- Store refresh tokens only in protected storage.
- Provide disconnect and revocation workflows.
- Never assume a successful connection authorizes every operation.

## 6. Supply-chain controls

Maintain an inventory of direct and transitive dependencies, versions, licenses, source, hashes and known advisories. Prefer pinned and reproducible dependency resolution. Verify package provenance/signatures when available. Review install scripts and native binaries. Generate a software bill of materials for release candidates where feasible.

## 7. Build and update integrity

Updates must be authenticated, integrity-checked and staged. Verify signature/hash before activation. Keep a known-good rollback path. Do not update privileged components from untrusted content or execute update instructions extracted from a webpage or issue comment.

## 8. Model and prompt supply chain

Record provider, model identifier/version where available, endpoint, configuration and prompt-template version. Evaluate provider changes before promotion. Do not treat a model alias as immutable identity. Protect system prompts and tool schemas from accidental disclosure, while recognizing that prompt secrecy is not a substitute for enforcement.

## 9. Incident response for leaked credentials

1. Revoke/rotate affected credential.
2. suspend connector or capability.
3. inspect access/audit history.
4. identify affected data and actions.
5. notify the user with known facts and uncertainty.
6. restore only after validation.
7. record root cause and corrective action.

## 10. Acceptance criteria

- Secret values never appear in ordinary logs or model context.
- Connector scopes are least-privilege.
- Revocation is testable.
- Dependencies are inventoried and pinned for release.
- Update integrity is verified before activation.
