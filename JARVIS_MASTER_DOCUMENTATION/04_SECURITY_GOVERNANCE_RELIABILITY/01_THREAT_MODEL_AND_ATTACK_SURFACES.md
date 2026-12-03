# Threat Model and Attack Surfaces

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

## Assets
Identity/session tokens, approval records, credentials, private conversations, personal/project data, memory banks, source code/artifacts, mission state, audit evidence, device trust, provider accounts, and host integrity.

## Threat actors
Malicious external content; compromised provider/integration; malicious or misconfigured tool; prompt-injection payload; compromised local process/account; supply-chain attacker; accidental operator error; over-privileged agent; data disclosure through logs/telemetry.

## Attack surfaces
Microphone/audio pipeline; local IPC/API; desktop UI and deep links; model prompts/tool calls; retrieved documents/web pages; plugins/connectors; worker processes; file/archive parsing; credential storage; update/install chain; network/provider endpoints; backup/restore; device/session handoff.

## Required mitigations
Authenticate local clients; enforce per-action policy; isolate workers; restrict filesystem/network; validate schemas and paths; defend against replay; redact logs; pin/review dependencies; verify update provenance; encrypt sensitive data; limit retention; protect backups; test prompt injection and indirect instruction attacks.

## Residual risk
A local personal assistant with broad integrations has meaningful residual risk. Maintain explicit threat assumptions, security test coverage, incident response, and user-visible limitations. A clean test suite is not proof of host cleanliness.
