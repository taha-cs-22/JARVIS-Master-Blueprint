# ADR-0012 — Universal Visual Presentation Engine

**Status:** Baseline. **Implementation authorization:** None.  
**Historical source:** JARVIS-ADR-017.

## Context
Users may request a view of a building, mission, agent, report, workflow, project, system, evidence set or simulation without knowing which dashboard exists.

## Decision
Resolve intent and authorized entity, then reuse or compose an appropriate visual view from reusable primitives. The engine is a presentation planner/renderer coordinator only.

## View contract
Each view declares ID/version, entity types, data sources/read models, access requirements, freshness, empty/loading/error states, interactions/command targets, export behavior and accessibility metadata. Data-bearing components disclose source, timestamp, missing fields, estimate/simulation status and limitations.

## Authority
One operational reality, multiple views. The engine cannot own authoritative mission/project state, invent missing data, grant access or execute commands. Commands route to owning services and the central action gate.

## Consequences
Requires entity resolution, typed read models, source/freshness binding, multi-view composition, context preservation and truthful fallback.
