# Master Capability Registry

**Status:** Approved design scope; implementation status must be independently verified. **Implementation authorization:** None by this registry.

| ID | Capability | Primary owner | Key interfaces / dependencies | Critical boundary |
|---|---|---|---|---|
| CAP-001 | Conversational Intelligence | Intelligence | Conversation Runtime, Model Gateway | Clarify; no direct execution |
| CAP-002 | Voice and Presence | Experience | Wake/STT/TTS, Presentation Controller | Local wake; modes locked |
| CAP-003 | Civilization OS / JARVIS City | Civilization | Registry, events, read models | Projection, not authority |
| CAP-004 | Agent Workforce | Operations | Scheduler, tools, work packages | Least privilege and explicit delegation |
| CAP-005 | Universal Knowledge Graph | Data | Entities, relations, provenance | Not source-of-truth replacement |
| CAP-006 | Digital Twin and Simulation | Simulation | Snapshots, models, scenarios | Production read-only |
| CAP-007 | Threat Intelligence and Digital Protection | Security | Permitted telemetry, incident workflow | Defensive, scoped |
| CAP-008 | Personal Operating System | Operations | Goals, projects, commitments | User-controlled |
| CAP-009 | Business Intelligence and Venture Studio | Intelligence | Research, economics, experiments | No outreach/spend without approval |
| CAP-010 | Engineering and Experimental Laboratory | Creation | Sandboxes, benchmarks, artifacts | Isolated and reproducible |
| CAP-011 | Opportunity Discovery and Strategic Foresight | Intelligence | Signals, evidence, scenarios | Hypotheses only until validated |
| CAP-012 | Digital Legacy and Knowledge Preservation | Data | Export, checksums, retention | User-selected data only |
| CAP-013 | Universal Interface and Device Ecosystem | Infrastructure | Device Gateway, context handoff | Device trust; no authority transfer |
| CAP-014 | Knowledge Verification Engine | Intelligence/Data | Claims, evidence, assessments | Similarity/model confidence is not truth |
| CAP-015 | Decision Intelligence | Intelligence | Options, constraints, evidence | Decision support, human choice |
| CAP-016 | What-if / Scenario Engine | Simulation | Twin snapshots, assumptions | No production mutation |
| CAP-017 | Human Attention Management | Experience/Operations | Notification policy, preferences | No covert attention surveillance |
| CAP-018 | Personal Data Sovereignty | Governance/Data | Data inventory, access, export, deletion | User control and scoped retention |
| CAP-019 | Evidence and Truth Provenance | Data/Governance | Source capture, hashes, audit | Claims trace to evidence |
| CAP-020 | Temporal Intelligence | Data/Operations | Event time, valid time, commitments | Preserve historical truth |
| CAP-021 | Reality Versioning and Branch Management | Data/Simulation | Snapshots, diffs, merge proposals | Simulation is not reality |
| CAP-022 | Systemic Risk and Cascade Analysis | Simulation/Governance | Dependency graph, failure scenarios | Analysis does not trigger response |
| CAP-023 | Personal Growth and Mastery | Learning/Experience | Competency maps, evidence | User-directed, no coercive scoring |
| CAP-024 | Universal Context Continuity | Runtime/Experience | Device trust, session packages | Minimal scoped context |
| CAP-025 | Capability Lifecycle and Compatibility | Civilization/Governance | Registry, versions, contracts | No self-activation or permission widening |
| CAP-026 | Universal Accessibility | Experience | UI/voice/device capabilities | Accessible alternatives for critical flows |
| CAP-027 | JARVIS Meta-Architecture | Governance/Architecture | Architecture metadata, ADRs | Proposes only; cannot self-approve |

## Integration constraints
- Evidence provenance extends knowledge verification and audit; it is not a duplicate truth store.
- Temporal Intelligence extends event, memory, and scheduling models.
- Context Continuity extends device trust and runtime session state; it does not transfer approvals.
- Capability Lifecycle extends Civilization OS registry/versioning.
- Meta-Architecture cannot change policy, permissions, approval rules, trust roots, or audit.
- Personal Data Sovereignty governs every data plane and connector.
- All capabilities share identity, policy, approval, audit, resource, and lifecycle services.
