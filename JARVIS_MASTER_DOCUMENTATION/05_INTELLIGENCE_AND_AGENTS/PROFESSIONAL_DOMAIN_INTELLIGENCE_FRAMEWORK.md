# Professional Domain Intelligence Framework — Master Specification

**Status:** Approved design scope. **Implementation authorization:** None.  
**Purpose:** Define how JARVIS builds and maintains deep professional competence instead of merely attaching a domain label to a generic agent.

## 1. Initial domain portfolio
The first approved technical/professional domains are:
1. Defensive Cybersecurity.
2. Software Engineering.
3. AI/ML Engineering.
4. Cloud, Infrastructure and Systems.
5. Business, Entrepreneurship and Monetization.
6. Research and Science.

The framework is extensible to additional technical domains through governed proposals. It is not a commitment to build every domain simultaneously.

## 2. Domain package
Every domain package must contain:
- Mission, scope, boundaries and prohibited actions.
- Competency ontology and prerequisite graph.
- Theory curriculum and practical skill progression.
- Canonical references and documentation, with license and freshness.
- Tool catalog with alternatives, versions, privileges and adoption gates.
- Safe labs, synthetic fixtures and reproducible environments.
- Project ladder from foundations to advanced applied work.
- Benchmark task catalog with baseline, held-out cases and negative controls.
- Evaluation rubric and calibrated mastery model.
- Data classification, privacy, security and human-review gates.
- Resource envelope and target-hardware profile.
- Failure modes, known limitations and refresh/deprecation policy.
- Cross-domain handoff contracts and evidence requirements.

## 3. Competency architecture
Skills are typed nodes: concept, method, practical operation, design capability, review capability and professional judgment. Edges express prerequisite, reinforces, applied-by, assessed-by and supersedes. Each skill defines observable outcomes, evidence types, assessment difficulty, prerequisites, tool requirements, freshness sensitivity and confidence.

Mastery levels are evidence-based:
- **Awareness:** can explain purpose and vocabulary.
- **Foundation:** can solve bounded guided tasks.
- **Applied:** can complete a practical task independently in a defined environment.
- **Advanced:** can design and troubleshoot nontrivial systems and justify trade-offs.
- **Reviewer/Architect:** can independently critique, verify and communicate limitations.

A level is not awarded from reading time, course completion, model confidence or one successful demo. Evidence must be diverse and recent enough for the skill's change rate.

## 4. Learning and capability loop
Assess baseline (opt-in) → map prerequisite gaps → propose curriculum → user chooses/approves plan → study and practice → lab → build project artifact → benchmark → independent review → update skill evidence → identify next gap. The user controls pace, sequence and scope. Learning recommendations are advisory.

## 5. Project ladder
Each domain provides progressively harder projects:
- Guided exercise with known answer.
- Small independent artifact.
- Integrated system with multiple components.
- Failure/security/performance testing.
- Realistic capstone in a safe owned environment.
- Independent review and reproducible handoff dossier.

Projects must declare scope, environment, allowed tools, data sources, success criteria, resource budget and prohibited actions. Live targets, external accounts and production systems are excluded unless separately authorized.

## 6. Benchmark and evaluation design
A benchmark task includes ID/version, skill, prompt/specification, input fixture, expected properties, scoring rubric, reference solution where appropriate, hidden/held-out tests, negative controls, safety constraints, runtime budget and evaluator. Prevent train/test leakage. Keep benchmark sets versioned independently from training/reference content.

Evaluation dimensions include correctness, completeness, reproducibility, source quality, safety, maintainability, calibration, practical success, latency, resource consumption and clarity. Scores must explain weighting and uncertainty. No single metric certifies professional competence.

## 7. Tools and technology
Tool catalogs are candidate inventories, not installation or execution permission. Before adoption assess license, maintenance, version, advisories, transitive dependencies, privilege, network behavior, data egress, telemetry, Windows support, offline mode, resource footprint, cost, rollback and exit path. Prefer simple existing tools before adding dependencies.

## 8. Specialist agent contract
A domain agent declares role, competency evidence, supported tasks, tools, data classes, memory scope, model profile, budget, environment, evaluation history, limitations and reviewer requirements. Domain expertise does not grant broad permissions. High-impact outputs require independent review.

## 9. Resource and hardware policy
Measure CPU, RAM, GPU/VRAM where available, storage, network, tokens/API, worker time and monetary cost. The current target class is resource-constrained Windows desktop with integrated graphics and no NVIDIA GPU. Prefer lightweight local tools and approved hosted inference where data policy permits. Heavy model runtimes, large downloads and paid services remain deferred pending benchmark and approval.

## 10. Safety boundaries
Cybersecurity work is defensive and scoped to owned/local fixtures by default. Business analysis must not fabricate market/customer evidence or make financial commitments. Research must not invent citations or data. AI/ML must preserve dataset splits and provenance. Infrastructure work must not provision cloud, expose public ingress or alter host settings without approval. All domains use the same central policy/approval/action gate.

## 11. Domain maturity levels
- **D0 Catalogued:** scope and ownership documented.
- **D1 Curriculum ready:** skill map and learning path exist.
- **D2 Lab ready:** safe reproducible labs and fixtures exist.
- **D3 Evaluated:** benchmark and rubric have evidence.
- **D4 Applied:** end-to-end project artifacts reviewed.
- **D5 Maintained:** references, tools, benchmarks and compatibility actively refreshed.

Do not claim a domain is mature at a level without its required artifacts and evidence.

## 12. Acceptance
Every domain has a complete package, skill-to-assessment mapping, licensed references, safe labs, reproducible projects, held-out benchmark, explicit limitations, resource profile, independent review and user-controlled learning plan.
