# System Context and External Actors

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

## System boundary
JARVIS is a local-first personal desktop operations platform. Its authoritative runtime, identity, policy, approval, audit, and mission state remain under the user's control. Desktop, voice, city, and device clients are interaction surfaces over that runtime.

## Actors
- Human owner: defines goals, approves consequential work, controls data and permissions.
- Desktop client: visual interaction and artifact review.
- Voice input/output: local wake, audio capture, STT/TTS.
- Specialist agents: bounded work-package execution.
- Model providers: untrusted inference services selected by data/cost policy.
- External connectors: opt-in access to apps and services.
- Local operating system: process, storage, device, notification, and credential facilities.
- Repositories and files: user-authorized source/artifact inputs.
- Trusted devices: enrolled clients with limited context access.

## Trust boundaries
Local process boundary; worker sandbox; model/provider boundary; connector/network egress boundary; device boundary; data sensitivity boundary; human approval boundary. Every crossing has authentication, authorization, data classification, audit, and failure behavior.

## Context diagram
```mermaid
flowchart LR
  U[Human Owner] <--> J[JARVIS Runtime]
  D[Desktop / City / Idea Workspace] <--> J
  V[Voice / Wake / STT / TTS] <--> J
  J <--> A[Bounded Agents and Tools]
  J <--> M[Model Providers]
  J <--> C[Opt-in Connectors]
  J <--> F[Local Files and Repositories]
  J <--> O[Operating System Services]
```

External systems are optional and untrusted. No external actor may become an authority over JARVIS policy or identity.
