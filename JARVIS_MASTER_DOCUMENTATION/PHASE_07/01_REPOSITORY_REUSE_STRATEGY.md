# Repository Reuse Strategy

**Status:** APPROVED DESIGN PRINCIPLE. **Implementation authorization:** None.

Reuse is selective, evidence-led, and subordinate to JARVIS architecture. Never adopt a codebase wholesale because it is popular or visually attractive.

## Evaluation dimensions
Product fit; architectural fit; license/attribution; security posture; maintainer activity; dependency health; data/network behavior; extension points; Windows compatibility; resource footprint; test quality; integration and maintenance cost; exit/rollback.

## Reuse outcomes
Adopt as dependency; wrap behind adapter; extract a small isolated pattern with attribution; study as reference; defer; reject. Every outcome records rationale, evidence, version/commit, license, known risks, and owner.

## Rules
Do not duplicate an existing JARVIS service. No candidate may bypass identity, policy, approval, audit, or resource controls. No new dependency or service deployment without explicit approval. Preserve an exit path and avoid irreversible data coupling.
