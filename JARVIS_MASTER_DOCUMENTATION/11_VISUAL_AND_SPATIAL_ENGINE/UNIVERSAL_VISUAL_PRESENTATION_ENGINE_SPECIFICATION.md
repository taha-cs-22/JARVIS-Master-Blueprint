# Universal Visual Presentation Engine — Detailed Specification

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

## Mission
Translate a user's request or conversational context into a truthful, accessible, resource-aware view of an authorized entity or workflow. It composes views; it does not create a new operational truth source.

## Input contract
Request ID; requesting principal; user intent; target entity/reference; current session/workspace; requested detail level; display capabilities; accessibility preferences; data access policy; resource budget; presentation mode; freshness requirements.

## Resolution pipeline
1. Parse visual intent: show, inspect, compare, monitor, explore, or edit a proposal.
2. Resolve target from explicit identifier and authorized context.
3. If materially ambiguous, ask one clarification.
4. Retrieve an access-filtered read model from the authoritative owner.
5. Validate freshness, provenance, sensitivity, and availability.
6. Select a reusable view template or compose a multi-view layout.
7. Choose detail/LOD based on screen, user request, and resource budget.
8. Render state with live/cached/estimated/simulated/unavailable labels.
9. Preserve deep links and return navigation.
10. Record view request and material interaction for audit where appropriate.

## View catalogue
City overview; district/neighborhood; building/facility; mission/work package; agent/workforce; project/artifact; architecture/dependency graph; evidence/claim; decision/scenario comparison; resource/health; approval/audit; timeline/history; Idea Workspace.

## View truth contract
Every displayed operational value includes source entity/read-model reference, last-updated time, freshness, status, and uncertainty. Missing data displays unknown/unavailable, never fabricated values. Simulated views carry branch ID and assumptions. A visual highlight is not an approval.

## Interaction
Selection navigates or inspects. Editing creates a proposal/draft. A consequential action creates a scope-bound approval request. No scene object directly executes tools or writes authoritative state.

## Layout and resource adaptation
Use responsive layout, progressive detail, culling, instancing, cached static geometry, and bounded animation. Under pressure reduce visual quality before voice/runtime/governance reliability. User override and reduced-motion preferences win.

## Security and accessibility
Apply the same access policy as source data. Hide restricted details. Provide keyboard/screen-reader navigation, captions, contrast, text scaling, reduced motion, and non-color status. Prevent screen capture or external sharing of sensitive views unless explicitly allowed.

## Acceptance
Target resolution, stale data, missing data, mixed sensitivity, simulation labeling, deep-link return, low-resource fallback, accessibility, and no-execution-from-view tests.
