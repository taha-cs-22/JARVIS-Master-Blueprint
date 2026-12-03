# Historical Batch 01 Requirement ID Crosswalk

**Status:** Design-level crosswalk reconstructed from the original Batch 01 traceability baseline and reconciled with current canonical specifications.  
**Implementation evidence:** Pending. A mapping does not mean implemented or tested.

## Product and interaction requirements

| Historical ID | Requirement intent | Current canonical mapping | Verification |
|---|---|---|---|
| JARVIS-REQ-PROD-001 | Unified personal AI platform, not merely chat UI or 3D scene | Product Requirements PRD-01; Master Architecture Detailed | Product architecture review |
| JARVIS-REQ-PROD-002 | One primary default identity/persona initially | Assistant Identity/Persona Governance; ADR-0001 | Persona and memory/permission invariance |
| JARVIS-REQ-VOICE-001 | Voice-first interaction | Voice-First Conversational Experience; ADR-0001 | Voice journey tests |
| JARVIS-REQ-VOICE-002 | Egyptian Arabic with natural technical English | Egyptian Arabic Conversational Specification | Dialect/code-switch benchmark |
| JARVIS-REQ-VOICE-003 | Local wake-word | Wake Word/Audio/Privacy Pipeline | Network-disconnected wake test |
| JARVIS-REQ-VOICE-004 | Interruption and turn management | Voice Runtime and Dialogue State Machine | Barge-in/endpointing tests |
| JARVIS-REQ-VOICE-005 | STT/TTS selected by benchmark | Egyptian Arabic STT/TTS Evaluation | Comparative benchmark and hard gates |
| JARVIS-REQ-UI-001 | Immersive large central purple Core | Energy Core and Visual Interaction; ADR-0003 | Visual state acceptance |
| JARVIS-REQ-UI-002 | Compact floating circular Core | Energy Core and Visual Interaction; ADR-0003 | Window/focus/visibility tests |
| JARVIS-REQ-UI-003 | Hidden UI with permitted background runtime | ADR-0003; Runtime Architecture | No auto-open, wake/runtime lifecycle |
| JARVIS-REQ-UI-004 | No transcript/chat-bubble-first conversation | Voice-First Experience; Desktop Workspaces | UX acceptance |
| JARVIS-REQ-UI-005 | Desktop Operations Center separate from voice Core | Desktop Workspaces and Navigation; Visual Presence | Workspace separation/navigation |

## Autonomy, missions and agents

| Historical ID | Requirement intent | Current canonical mapping | Verification |
|---|---|---|---|
| JARVIS-REQ-AUTO-001 | Suggest autonomy; research/analyze/discover/simulate/propose; execution needs approval | ADR-0001/0008; Policy/Approval/Action Gate | Denial without scoped approval |
| JARVIS-REQ-AUTO-002 | Agents cannot self-authorize policy/permission/identity changes | CAP-027; Governance District; ADR-0008 | Adversarial authority tests |
| JARVIS-REQ-MSN-001 | Coordinated goals represented as Missions | Mission and Work Package Lifecycle | Mission contract/state tests |
| JARVIS-REQ-AGT-001 | Agent identity, role, skills, model, memory, permissions, budget, audit | CAP-004; Agent Workforce Contracts | Agent profile/scope tests |
| JARVIS-REQ-AGT-002 | Preserve disagreement; no fabricated consensus | CAP-004; Agent Arbitration/Review | Conflict and escalation tests |
| JARVIS-REQ-OPS-001 | Separate execution from human control/approval plane | Master Architecture Detailed; Action Gate | Control-plane isolation |
| JARVIS-REQ-OPS-002 | Verify mission completion against acceptance | Quality Gates; Mission Lifecycle | False-completion tests |

## Memory, knowledge and governance

| Historical ID | Requirement intent | Current canonical mapping | Verification |
|---|---|---|---|
| JARVIS-REQ-MEM-001 | Hindsight is advisory, never policy/authorization/audit authority | ADR-0009; Memory and Knowledge Architecture | Authority separation |
| JARVIS-REQ-MEM-002 | Preserve source/time/provenance/confidence/verification/sensitivity/access/relations/version | CAP-019; Universal Knowledge Graph | Provenance completeness |
| JARVIS-REQ-GOV-001 | Policy, authorization and audit independent of memory | Governance Master Architecture | Deny/authority boundary tests |
| JARVIS-REQ-GOV-002 | Approvals scoped to action/target/environment/resources/conditions/validity | ADR-0008; Approval Contracts | Scope mismatch/expiry tests |
| JARVIS-REQ-GOV-003 | Core policy/permission changes require explicit human authorization | Governance District; CAP-027 | Protected-setting tests |
| JARVIS-REQ-GOV-004 | Material operations auditable and attributable | Audit Ledger Architecture | Audit completeness/integrity |

## Civilization and visual requirements

| Historical ID | Requirement intent | Current canonical mapping | Verification |
|---|---|---|---|
| JARVIS-REQ-CIV-001 | Civilization integrated in JARVIS Desktop | Civilization City Master Blueprint; Desktop Workspaces | Desktop navigation |
| JARVIS-REQ-CIV-002 | Infinite extensibility | City Master Blueprint v2.0 | Logical expansion/LOD |
| JARVIS-REQ-CIV-003 | Hybrid radial/organic/independent zones | City Master Blueprint; District Directory | Spatial design review |
| JARVIS-REQ-CIV-004 | Living presentation plus professional operations | City/Visual Engine; City Dashboard Contract | Visual/operational acceptance |
| JARVIS-REQ-CIV-005 | City reflects real runtime; no parallel authority | ADR-0004; City Projection Read Models | Provenance/no-fabrication |
| JARVIS-REQ-CIV-006 | Multi-level navigation across districts/buildings/agents/missions/events | District/Building Blueprints; City Dashboard | Navigation/LOD tests |
| JARVIS-REQ-CIV-007 | Logical world persists while only authorized background work continues | Civilization OS; Runtime Architecture | Persistence and background lifecycle |
| JARVIS-REQ-CIV-008 | Streaming/LOD/resource-aware rendering | Rendering Performance Specification | Frame/memory tests |
| JARVIS-REQ-CIV-009 | Voice opens relevant buildings/missions/dashboards/reports | Voice Runtime; City Building Interaction | Voice deep-link tests |

## Infrastructure and quality requirements

| Historical ID | Requirement intent | Current canonical mapping | Verification |
|---|---|---|---|
| JARVIS-REQ-INF-001 | Local-first hybrid with offline degradation | ADR-0007; Local/Hybrid Infrastructure | Network-loss tests |
| JARVIS-REQ-INF-002 | Runtime separate from UI | ADR-0002; Runtime Architecture | UI-close/reconnect tests |
| JARVIS-REQ-INF-003 | Core runtime/authorized work outranks visuals | Resource Budget and Adaptive Execution | Pressure/priority tests |
| JARVIS-REQ-INF-004 | Benchmark technical choices on target hardware | Phase 07 Adoption Governance | Reproducible target-hardware tests |
| JARVIS-REQ-ARC-001 | Replaceable components behind contracts | Master Architecture; Adapter Boundaries | Contract/substitution tests |
| JARVIS-REQ-ARC-002 | Avoid unnecessary distributed complexity | Master Architecture Detailed | Architecture review |
| JARVIS-REQ-REL-001 | Checkpoints, controlled retries and recovery | Reliability/Recovery; Mission Lifecycle | Failure injection |
| JARVIS-REQ-REL-002 | Retries do not duplicate side effects | Work Package/Tool Contracts | Idempotency tests |
| JARVIS-REQ-SEC-001 | External integrations isolated and least privilege | External Relations; Security Governance | Connector isolation tests |

## Historical functional and non-functional IDs
All 67 original Batch 01 `FR-*` identifiers were re-extracted from `JARVIS_MASTER_DOCUMENTATION/01_PRODUCT_FOUNDATION/03_FUNCTIONAL_REQUIREMENTS.md` in the original Batch 01 ZIP and compared bidirectionally with `01_PRODUCT_FOUNDATION/FUNCTIONAL_REQUIREMENTS_DETAILED.md`. All 67 historical IDs are present; no historical ID is missing, renamed, or unexpectedly substituted. The current detailed specification now contains 77 unique IDs: 67 historical requirements plus ten later approved additions, including the restored `FR-A11Y-001`. The 46 original Batch 01 `NFR-*` identifiers were independently confirmed in the original `04_NON_FUNCTIONAL_REQUIREMENTS.md` source and are present in `NON_FUNCTIONAL_REQUIREMENTS_DETAILED.md` (identifier-level evidence only).

## Traceability status
All historical Batch 01 requirement IDs are mapped to current design documents and intended verification groups. Code references, commits, actual test IDs/results, evidence artifacts and human acceptance remain pending until an implementation work package is separately authorized and executed.


## Batch 59 follow-up — FR identifier reconciliation (resolved at identifier level)

A static identifier extraction from the current `FUNCTIONAL_REQUIREMENTS_DETAILED.md` found 76 unique `FR-*` identifiers. Ten are explicitly labeled as later approved capability additions in the final section: `FR-DATA-001`, `FR-EVID-001`, `FR-TIME-001`, `FR-BRANCH-001`, `FR-RISK-001`, `FR-GROWTH-001`, `FR-CONTEXT-001`, `FR-CAP-001`, `FR-A11Y-001`, and `FR-META-001`. This leaves 66 identifiers in the current file outside that later-addition list.

The historical source inventory/checkpoint records 67 historical Batch 01 `FR-*` identifiers. Therefore the current document-level count does **not** independently substantiate the claim that all 67 historical identifiers are retained: one historical identifier is either absent from the current detailed specification, represented under a different identifier, or the historical count needs correction. The original Batch 01 identifier list must be re-extracted from the source archive before deciding which explanation is correct.

The current detailed NFR specification contains 46 unique `NFR-*` identifiers, matching the recorded historical count of 46 at the identifier-count level. This is not paragraph-level semantic proof.

**Disposition:** unresolved traceability defect; no identifier has been invented or silently added. Do not claim complete FR identifier preservation until the original source list is compared item-by-item. This finding does not alter any approved product decision or authorize implementation.
