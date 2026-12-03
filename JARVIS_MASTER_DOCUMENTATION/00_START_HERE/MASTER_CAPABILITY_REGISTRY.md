# Master Capability Registry

**Status:** Approved design scope; implementation status must be independently verified. **Implementation authorization:** None by this registry.  
**Canonical dossier directory:** `19_CAPABILITY_DOSSIERS/`.

| ID | Capability | Primary owner | Key interfaces / dependencies | Critical boundary | Dossier |
|---|---|---|---|---|---|
| CAP-001 | Conversational Intelligence | Intelligence | Conversation Runtime, Model Gateway | Clarify; no direct execution | [001](../19_CAPABILITY_DOSSIERS/CAP-001_CONVERSATIONAL_INTELLIGENCE.md) |
| CAP-002 | Voice and Presence | Experience | Wake/STT/TTS, Presentation Controller | Local wake; modes locked | [002](../19_CAPABILITY_DOSSIERS/CAP-002_VOICE_AND_PRESENCE.md) |
| CAP-003 | Civilization OS / JARVIS City | Civilization | Registry, events, read models | Projection, not authority | [003](../19_CAPABILITY_DOSSIERS/CAP-003_CIVILIZATION_OS_AND_CITY.md) |
| CAP-004 | Agent Workforce | Operations | Scheduler, tools, work packages | Least privilege and explicit delegation | [004](../19_CAPABILITY_DOSSIERS/CAP-004_AGENT_WORKFORCE.md) |
| CAP-005 | Universal Knowledge Graph | Data | Entities, relations, provenance | Not source-of-truth replacement | [005](../19_CAPABILITY_DOSSIERS/CAP-005_UNIVERSAL_KNOWLEDGE_GRAPH.md) |
| CAP-006 | Digital Twin and Simulation | Simulation | Snapshots, models, scenarios | Production read-only | [006](../19_CAPABILITY_DOSSIERS/CAP-006_DIGITAL_TWIN_AND_SIMULATION.md) |
| CAP-007 | Threat Intelligence and Digital Protection | Security | Permitted telemetry, incident workflow | Defensive, scoped | [007](../19_CAPABILITY_DOSSIERS/CAP-007_THREAT_INTELLIGENCE_AND_DIGITAL_PROTECTION.md) |
| CAP-008 | Personal Operating System | Operations | Goals, projects, commitments | User-controlled | [008](../19_CAPABILITY_DOSSIERS/CAP-008_PERSONAL_OPERATING_SYSTEM.md) |
| CAP-009 | Business Intelligence and Venture Studio | Intelligence | Research, economics, experiments | No outreach/spend without approval | [009](../19_CAPABILITY_DOSSIERS/CAP-009_BUSINESS_INTELLIGENCE_AND_VENTURE_STUDIO.md) |
| CAP-010 | Engineering and Experimental Laboratory | Creation | Sandboxes, benchmarks, artifacts | Isolated and reproducible | [010](../19_CAPABILITY_DOSSIERS/CAP-010_ENGINEERING_AND_EXPERIMENTAL_LABORATORY.md) |
| CAP-011 | Opportunity Discovery and Strategic Foresight | Intelligence | Signals, evidence, scenarios | Hypotheses only until validated | [011](../19_CAPABILITY_DOSSIERS/CAP-011_OPPORTUNITY_DISCOVERY_AND_STRATEGIC_FORESIGHT.md) |
| CAP-012 | Digital Legacy and Knowledge Preservation | Data | Export, checksums, retention | User-selected data only | [012](../19_CAPABILITY_DOSSIERS/CAP-012_DIGITAL_LEGACY_AND_KNOWLEDGE_PRESERVATION.md) |
| CAP-013 | Universal Interface and Device Ecosystem | Infrastructure | Device Gateway, context handoff | Device trust; no authority transfer | [013](../19_CAPABILITY_DOSSIERS/CAP-013_UNIVERSAL_INTERFACE_AND_DEVICE_ECOSYSTEM.md) |
| CAP-014 | Knowledge Verification Engine | Intelligence/Data | Claims, evidence, assessments | Similarity/model confidence is not truth | [014](../19_CAPABILITY_DOSSIERS/CAP-014_KNOWLEDGE_VERIFICATION_ENGINE.md) |
| CAP-015 | Decision Intelligence | Intelligence | Options, constraints, evidence | Decision support, human choice | [015](../19_CAPABILITY_DOSSIERS/CAP-015_DECISION_INTELLIGENCE.md) |
| CAP-016 | What-if / Scenario Engine | Simulation | Twin snapshots, assumptions | No production mutation | [016](../19_CAPABILITY_DOSSIERS/CAP-016_WHAT_IF_SCENARIO_ENGINE.md) |
| CAP-017 | Human Attention Management | Experience/Operations | Notification policy, preferences | No covert attention surveillance | [017](../19_CAPABILITY_DOSSIERS/CAP-017_HUMAN_ATTENTION_MANAGEMENT.md) |
| CAP-018 | Personal Data Sovereignty | Governance/Data | Data inventory, access, export, deletion | User control and scoped retention | [018](../19_CAPABILITY_DOSSIERS/CAP-018_PERSONAL_DATA_SOVEREIGNTY.md) |
| CAP-019 | Evidence and Truth Provenance | Data/Governance | Source capture, hashes, audit | Claims trace to evidence | [019](../19_CAPABILITY_DOSSIERS/CAP-019_EVIDENCE_AND_TRUTH_PROVENANCE.md) |
| CAP-020 | Temporal Intelligence | Data/Operations | Event time, valid time, commitments | Preserve historical truth | [020](../19_CAPABILITY_DOSSIERS/CAP-020_TEMPORAL_INTELLIGENCE.md) |
| CAP-021 | Reality Versioning and Branch Management | Data/Simulation | Snapshots, diffs, merge proposals | Simulation is not reality | [021](../19_CAPABILITY_DOSSIERS/CAP-021_REALITY_VERSIONING_AND_BRANCH_MANAGEMENT.md) |
| CAP-022 | Systemic Risk and Cascade Analysis | Simulation/Governance | Dependency graph, failure scenarios | Analysis does not trigger response | [022](../19_CAPABILITY_DOSSIERS/CAP-022_SYSTEMIC_RISK_AND_CASCADE_ANALYSIS.md) |
| CAP-023 | Personal Growth and Mastery | Learning/Experience | Competency maps, evidence | User-directed, no coercive scoring | [023](../19_CAPABILITY_DOSSIERS/CAP-023_PERSONAL_GROWTH_AND_MASTERY.md) |
| CAP-024 | Universal Context Continuity | Runtime/Experience | Device trust, session packages | Minimal scoped context | [024](../19_CAPABILITY_DOSSIERS/CAP-024_UNIVERSAL_CONTEXT_CONTINUITY.md) |
| CAP-025 | Capability Lifecycle and Compatibility | Civilization/Governance | Registry, versions, contracts | No self-activation or permission widening | [025](../19_CAPABILITY_DOSSIERS/CAP-025_CAPABILITY_LIFECYCLE_AND_COMPATIBILITY.md) |
| CAP-026 | Universal Accessibility | Experience | UI/voice/device capabilities | Accessible alternatives for critical flows | [026](../19_CAPABILITY_DOSSIERS/CAP-026_UNIVERSAL_ACCESSIBILITY.md) |
| CAP-027 | JARVIS Meta-Architecture | Governance/Architecture | Architecture metadata, ADRs | Proposes only; cannot self-approve | [027](../19_CAPABILITY_DOSSIERS/CAP-027_JARVIS_META_ARCHITECTURE.md) |

## Integration constraints
- Evidence provenance extends knowledge verification and audit; it is not a duplicate truth store.
- Temporal Intelligence extends event, memory, and scheduling models.
- Context Continuity extends device trust and runtime session state; it does not transfer approvals.
- Capability Lifecycle extends Civilization OS registry/versioning.
- Meta-Architecture cannot change policy, permissions, approval rules, trust roots, or audit.
- Personal Data Sovereignty governs every data plane and connector.
- All capabilities share identity, policy, approval, audit, resource, and lifecycle services.
