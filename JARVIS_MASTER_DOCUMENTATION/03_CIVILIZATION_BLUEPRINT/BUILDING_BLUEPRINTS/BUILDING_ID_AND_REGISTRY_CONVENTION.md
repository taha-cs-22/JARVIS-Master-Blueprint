# Building ID and Registry Convention

**Status:** Canonical design convention. **Implementation authorization:** None.

## Canonical identifiers
Use the form JVC-XX-BNN:
- JVC = JARVIS Virtual Civilization.
- XX = stable district number 00–12; XF represents Expansion Frontier.
- BNN = two-digit building sequence within that district.

Examples: JVC-00-B01, JVC-01-B04, JVC-12-B03, JVC-XF-B02.

Neighborhood IDs use JVC-XX-N-AREA. Facilities use the parent building ID plus FNN. Operational bindings retain their own service/entity IDs and are referenced, not renamed.

## Existing shorthand in authored files
Some earlier building catalogs use shorthand such as B-00-01 or B-01-04. Treat these as display aliases only. Normalize them to canonical IDs:
- B-00-01 → JVC-00-B01
- B-01-04 → JVC-01-B04
- In general B-XX-NN → JVC-XX-BNN

The canonical ID is the registry key. Do not create duplicate entities for aliases.

## Registry invariants
IDs are immutable after registration. Renaming a building changes display metadata, not its ID. Retired IDs are never reused. Merges preserve redirects and history. A building may have one spatial parent and multiple semantic/operational relationships. IDs do not grant access or authority.

## Acceptance
No duplicate canonical IDs; all district/neighborhood/building references resolve; aliases map to one canonical record; retirement and migration preserve historical references.
