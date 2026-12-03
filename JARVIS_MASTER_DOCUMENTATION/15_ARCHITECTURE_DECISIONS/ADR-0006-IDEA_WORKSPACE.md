# ADR-0006 — Collaborative Idea Workspace

**Status:** Accepted user decision. **Decision class:** Product invariant. **Implementation authorization:** Not granted.

## Context
The user wants JARVIS to co-develop ideas conversationally and visually before any implementation work begins.

## Decision
During ideation, an optional split-screen Idea Workspace displays:
- one side: live JARVIS conversation/voice interaction;
- other side: dynamic visual model of the idea/project, including goals, features, workflows, architecture, interfaces, dependencies, risks and design.

User and JARVIS collaboratively add, modify, compare, annotate and refine elements.

## Versioning and provenance
Edits are versioned with author, timestamp, rationale and source. Preserve alternatives and conflicts. Distinguish user-confirmed information from assistant suggestions, assumptions and external evidence.

## Approval boundary
A refined proposal snapshot includes scope, dependencies, risks, budget and acceptance criteria. Explicit approval is required before generating implementation-ready work packages. Execution still requires the ordinary action gate and scoped approval. Material edits invalidate approval.

## Consequences
Idea Workspace is a design surface, not a task execution console. It needs graph/document model, versioning, provenance, comparison, rollback, context continuity and accessibility.

## Rejected alternatives
Automatically turning every discussed idea into tasks or dispatching agents before plan acceptance is rejected.

## Revisit
Layout and collaboration may evolve, but approval and provenance boundaries remain unless the user explicitly changes them.
