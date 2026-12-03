# Master Building Catalog

**Status:** APPROVED DESIGN CATALOG. **Implementation authorization:** None.  
**Canonical ID format:** `JVC-XX-BNN`; Expansion Frontier uses `JVC-XF-BNN`. See `BUILDING_BLUEPRINTS/BUILDING_ID_AND_REGISTRY_CONVENTION.md`.

Every row is a logical building registry entity. It is not evidence that the corresponding software service exists. Activation requires owner, capability mapping, interfaces, data classes, permissions, resource budget, lifecycle, health source, and acceptance evidence.

| Canonical ID | Building | Primary responsibility |
|---|---|---|
| JVC-00-B01 | Core Chamber | Runtime/session projection |
| JVC-00-B02 | Orchestration Plaza | Mission and work-package projection |
| JVC-00-B03 | Identity Atrium | Principal/device identity projection |
| JVC-00-B04 | Policy Hall | Policy decision visibility |
| JVC-00-B05 | Approval Forum | Human approval workflow |
| JVC-00-B06 | Audit Archive | Audit history and integrity |
| JVC-00-B07 | Nexus Concourse | Cross-district navigation |
| JVC-01-B01 | Reasoning Quarter | Intent, clarification and planning |
| JVC-01-B02 | Research Library | Source discovery and synthesis |
| JVC-01-B03 | Knowledge Graph Conservatory | Entity graph and retrieval |
| JVC-01-B04 | Model Gateway Exchange | Provider routing |
| JVC-01-B05 | Verification Observatory | Claim/evidence assessment |
| JVC-01-B06 | Decision Studio | Decision analysis |
| JVC-01-B07 | Professional Domain Academy | Curricula and mastery evidence |
| JVC-02-B01 | Software Foundry | Software engineering |
| JVC-02-B02 | Product Factory | Product lifecycle |
| JVC-02-B03 | Design Atelier | UX and visual design |
| JVC-02-B04 | Engineering Workshop | Isolated experiments |
| JVC-02-B05 | Quality Works | Independent verification |
| JVC-02-B06 | Artifact Vault | Artifact lineage and retention |
| JVC-03-B01 | Digital Twin Harbor | System twin registry |
| JVC-03-B02 | What-if Laboratory | Scenario simulation |
| JVC-03-B03 | Scenario Theater | Scenario comparison |
| JVC-03-B04 | Experiment Range | Controlled experiments |
| JVC-03-B05 | Reality Branch Registry | Snapshot and branch lifecycle |
| JVC-03-B06 | Risk Observatory | Systemic risk and cascade analysis |
| JVC-04-B01 | Capability Registry Hall | Canonical entity registry |
| JVC-04-B02 | Lifecycle Quarter | Capability lifecycle |
| JVC-04-B03 | Agent Society Commons | Workforce projection |
| JVC-04-B04 | Economy Exchange | Resource economy |
| JVC-04-B05 | City History Museum | Event history and archives |
| JVC-04-B06 | Archive and Regeneration Complex | Preservation and restoration |
| JVC-05-B01 | Trust Citadel | Identity and device trust |
| JVC-05-B02 | Policy Court | Policy governance |
| JVC-05-B03 | Approval Chamber | Approval lifecycle |
| JVC-05-B04 | Privacy Office | Data sovereignty operations |
| JVC-05-B05 | Compliance Observatory | Evidence and control review |
| JVC-05-B06 | Rights and Sovereignty Center | User rights and data controls |
| JVC-06-B01 | Runtime Station | Background runtime lifecycle |
| JVC-06-B02 | Compute Campus | Resource scheduling |
| JVC-06-B03 | Storage District | Persistence and retention |
| JVC-06-B04 | Network Exchange | IPC and network controls |
| JVC-06-B05 | Device Integration Hub | Device trust and handoff |
| JVC-06-B06 | Reliability Control | Backup and recovery |
| JVC-07-B01 | Discovery Frontier | Discovery queue |
| JVC-07-B02 | Opportunity Observatory | Strategic foresight |
| JVC-07-B03 | Research Expeditions | Bounded research |
| JVC-07-B04 | External Intelligence Port | Untrusted external intake |
| JVC-07-B05 | Unknown Vault | Unresolved unknowns |
| JVC-07-B06 | Possibility Observatory | New capability proposals |
| JVC-08-B01 | Threat Intelligence Bastion | Defensive threat intelligence |
| JVC-08-B02 | Defensive Operations Center | Incident triage and containment proposals |
| JVC-08-B03 | Backup Sanctuary | Backup and integrity |
| JVC-08-B04 | Recovery Foundry | Restore and continuity |
| JVC-08-B05 | Continuity Watch | Health and degradation |
| JVC-08-B06 | Regeneration Complex | Controlled restoration |
| JVC-09-B01 | Project Estates | Project and goal registry |
| JVC-09-B02 | Artifact Gallery | Artifact portfolio |
| JVC-09-B03 | Capability Registry Annex | Capability catalog view |
| JVC-09-B04 | Resource Treasury | Budget and usage projection |
| JVC-09-B05 | Digital Legacy Archive | Long-term preservation |
| JVC-09-B06 | Ownership and Provenance Registry | Ownership, license and lineage |
| JVC-10-B01 | Provider Embassy | Provider terms and profiles |
| JVC-10-B02 | Connector Port | External application connectors |
| JVC-10-B03 | Partner Exchange | Approved collaboration |
| JVC-10-B04 | API Customs | Payload and egress validation |
| JVC-10-B05 | Trust Federation Gate | Cross-system identity |
| JVC-10-B06 | External Data Review Office | Data-transfer review |
| JVC-11-B01 | Personal OS Quarter | Goals, projects and commitments |
| JVC-11-B02 | Learning Academy | Curricula and practice |
| JVC-11-B03 | Mastery Garden | Competency evidence |
| JVC-11-B04 | Attention Sanctuary | Notification governance |
| JVC-11-B05 | Accessibility Commons | Accessible interaction |
| JVC-11-B06 | Routine and Reflection Studio | User-defined routines |
| JVC-11-B07 | Human Control Center | User preferences and overrides |
| JVC-12-B01 | Specialist World Gateways | Specialist world registry |
| JVC-12-B02 | Domain Network | Cross-domain relationships |
| JVC-12-B03 | Cross-World Transit | Scoped world handoff |
| JVC-12-B04 | Shared Research Nexus | Shared evidence and references |
| JVC-12-B05 | Federation Trust Exchange | World-to-world trust |
| JVC-12-B06 | World Lifecycle Observatory | World compatibility and lifecycle |
| JVC-XF-B01 | Unmapped Territories | Unknown problem spaces |
| JVC-XF-B02 | Possibility Observatory | Capability hypotheses |
| JVC-XF-B03 | New World Incubator | Specialist-world design sandbox |
| JVC-XF-B04 | Frontier Quarantine Zone | Untrusted artifact isolation |
| JVC-XF-B05 | Frontier Review Council | Human-led proposal review |
| JVC-XF-B06 | Expansion Registry | Accepted/rejected/deferred proposal lineage |

## Catalog invariants
- IDs are immutable and never reused.
- Aliases normalize to one canonical ID.
- Every building has one spatial parent but may have multiple semantic relationships.
- Buildings do not grant access or authority.
- City projections must derive actual status from authoritative services.
- A building may be simulated or proposed without being Active.
