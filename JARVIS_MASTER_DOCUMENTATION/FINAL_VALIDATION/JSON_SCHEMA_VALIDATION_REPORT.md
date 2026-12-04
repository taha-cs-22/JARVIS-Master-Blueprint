# JSON Schema Validation Report

**Date:** 2026-12-03  
**Scope:** 47 files in `17_SCHEMAS_AND_CONTRACTS/jsonschema`.  
**Status:** JSON syntax verified; full contract validation pending.

## Results
- 28 pre-existing schema files were fetched from GitHub and parsed successfully as JSON in the earlier validation pass.
- 19 new schema files (Batch 37) were parsed as JSON immediately before their GitHub blobs were created.
- The repository tree now contains 47 schema files.

## Coverage
Mission, work package, agent, approval, approval request, policy bundle/decision, event, evidence, device context/enrollment, accessibility profile, resource budget/usage, capability, claim, reality branch, decision, tool, workflow, project, goal, commitment, city building, simulation snapshot/result/parameters, architecture change, benchmark run, domain competency, data sovereignty, export, retention, memory, knowledge, audit, incident, artifact, notification, connector grant/descriptor, skill, spatial entity, source, work result, and API error.

## Important limitation
JSON parsing only proves syntactic validity. It does not prove Draft 2020-12 meta-schema validity, business-rule correctness, permission enforcement, instance conformance, compatibility, or production readiness. These checks remain required.


## Batch 90 static structural recheck — 2026-12-03

All 47 schema files were individually fetched again from the current documentation branch and parsed as JSON.

- Files fetched and parsed: 47/47.
- Declared dialect: Draft 2020-12 in 47/47.
- Non-empty, unique top-level $id values: 47/47.
- $ref, $dynamicRef and $recursiveRef keywords: 0 occurrences.
- Nested required arrays inspected: 59; every required property name was present in the corresponding properties object.
- Enum arrays inspected: 66; no empty enum arrays.
- Regex pattern expressions inspected: 24; all compiled under the JavaScript RegExp engine.
- Static structural findings: 0.

**Limitations remain:** This custom static inspection is not official Draft 2020-12 meta-schema validation. No positive/negative instance fixture suite was executed. Runtime validator behavior, business semantics, API/event consumer compatibility, migration behavior and authorization enforcement remain unverified. The absence of $ref keywords means there are no in-repository $ref targets to resolve in this set, but it does not prove broader contract compatibility.


## 2026-12-05 — current-branch schema re-fetch

All 47 schema blobs were individually fetched again from the current working branch.

- JSON parse: **47/47 successful**.
- Declared dialect: **Draft 2020-12 in 47/47**.
- Top-level schema IDs: **47 unique non-empty values** (the IDs correspond to the schema filenames).
- In-repository `$ref` keywords: **0** in this schema set.

This is a repeat syntax/dialect/identifier check only. It is **not** official meta-schema validation, positive/negative instance testing, cross-field/business-rule validation, compatibility testing or runtime authorization proof. Those remain release blockers.
