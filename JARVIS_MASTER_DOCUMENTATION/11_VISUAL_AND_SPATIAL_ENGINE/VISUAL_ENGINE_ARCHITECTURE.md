# Visual and Spatial Engine Architecture

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

The visual engine renders three distinct concepts: visibility mode (Immersive/Compact/Hidden), presentation identity (Energy Core/Avatar/Hybrid), and spatial world (JARVIS City/Idea Workspace). They must remain separate state dimensions.

## Rendering pipeline
Authoritative runtime read models → projection adapter → scene graph/UI state → visual renderer. The renderer never writes authoritative mission/policy state. Simulated ambience is clearly distinguished from operational facts.

## Visual language
Purple holographic Energy Core; professional high-quality 3D/game-like city aesthetic; restrained motion; legible state cues; no dashboard text wall in Immersive mode. Avatar inspiration is a presentation reference only, not a change of identity/persona.

## Adaptive controller
Inputs: user override, attention/context, activity, operational state, accessibility, resource pressure. Outputs: presentation choice and transition. Hard constraints: Hidden never auto-opens; visibility lock respected; presentation cannot alter permissions, voice, memory, autonomy, or approval.

## Performance
Progressive rendering, level of detail, capped frame rate, reduced-motion and low-effects modes, integrated-GPU benchmark, and graceful fallback. Voice and runtime control take priority over visual effects.
