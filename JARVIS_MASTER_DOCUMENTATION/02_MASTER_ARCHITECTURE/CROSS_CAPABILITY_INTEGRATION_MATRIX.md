# Cross-Capability Integration Matrix

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

| Capability | Primary owner | Consumes | Produces / integrates |
|---|---|---|---|
| Voice-first experience | Experience | Audio, session, identity | Conversation Runtime |
| Adaptive presentation | Visual Engine | Context, attention prefs, runtime state | Presentation state only |
| Idea Workspace | Experience/Creation | Conversation, artifacts, versions | Proposal and approval |
| Civilization OS | Civilization | Runtime events and registry | City projections |
| Agent workforce | Operations | Approved work packages | Structured outputs/evidence |
| Knowledge graph | Data | Verified records and relations | Context/research retrieval |
| Knowledge verification | Intelligence/Data | Claims and sources | Claim assessments |
| Decision intelligence | Intelligence | Evidence, options, constraints | Decision brief |
| Digital twin | Simulation | Snapshots, models, assumptions | Scenario results |
| Reality versioning | Data/Simulation | Snapshots and diffs | Branches/merge proposals |
| Systemic risk | Simulation/Governance | Dependency graph | Risk scenarios |
| Personal OS | Operations | User goals and commitments | Plans and reminders |
| Personal growth | Learning | Goals and evidence | Mastery estimates |
| Venture studio | Intelligence | Market evidence and assumptions | Venture dossier |
| Engineering lab | Creation | Approved experiment package | Reproducible artifacts |
| Threat protection | Security | Permitted telemetry and intel | Incident proposals |
| Digital legacy | Data | User-selected artifacts | Verified export package |
| Device ecosystem | Infrastructure | Device identity and trust | Session handoff |
| Data sovereignty | Governance | Data inventory and consent | Access/export/retention decisions |
| Temporal intelligence | Data/Operations | Events and valid time | Temporal queries/reminders |
| Capability lifecycle | Civilization/Governance | Contracts and compatibility | Lifecycle transitions |
| Accessibility | Experience | Preferences and device capabilities | Alternative presentations |
| Meta-Architecture | Governance/Architecture | Architecture metadata | Architecture change proposals |

## Invariants
One identity and policy authority; one authoritative runtime state owner; provenance survives handoffs; read models cannot authorize writes; simulation cannot mutate production; presentation cannot change permissions/autonomy; new capabilities require registry, contract, security, resource, and acceptance review.
