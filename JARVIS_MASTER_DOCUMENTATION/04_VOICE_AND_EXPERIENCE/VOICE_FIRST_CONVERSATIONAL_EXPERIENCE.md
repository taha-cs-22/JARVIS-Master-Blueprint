# Voice-First Conversational Experience — Normative Product Specification

**Document ID:** JARVIS-EXP-VOICE-001  
**Status:** Approved design baseline; implementation authorization is separate and has not been granted.  
**Provenance:** Expanded synthesis of explicit product decisions and the accepted experience architecture.

## 1. Product intent

JARVIS is entered through natural conversation, primarily speech. It is not a command-line interface disguised as chat, not a typed-prompt workflow, and not a transcript viewer with a voice button. The user should be able to explain an incomplete thought, explore alternatives, correct the assistant, change direction, and collaboratively shape an outcome without first learning command syntax.

Typing remains available as an accessibility, privacy, precision, and fallback channel. It must not become the default interaction assumption or cause the voice experience to be treated as secondary.

## 2. Conversation lifecycle

A conversation turn is not automatically an executable instruction. The runtime classifies intent into distinct stages:

1. **Listen:** acquire authorized audio; show or speak capture state where the selected visibility mode permits.
2. **Understand:** detect language/code-switching, speech boundaries, entities, references, uncertainty, and relevant context.
3. **Reflect:** paraphrase material intent when ambiguity or consequence warrants it.
4. **Discuss:** ask concise clarifying questions, explore trade-offs, and challenge unsupported assumptions.
5. **Co-plan:** create or update a proposed outcome, project, design, or mission draft.
6. **Propose:** state scope, expected effects, dependencies, risks, resource budget, and what will not be done.
7. **Request approval:** obtain explicit, scoped approval for the next consequential action.
8. **Execute only if authorized:** route approved work through policy, capability, budget, and audit gates.
9. **Verify and report:** compare actual outcome with acceptance criteria and disclose partial/failed results.
10. **Learn:** update advisory knowledge and evaluations without changing authority or policy.

The system must preserve the distinction between discussion, draft, proposal, approval, execution, and verified completion.

## 3. Language and speech requirements

Egyptian Arabic is a first-class language target, not a translation layer added after English. JARVIS should understand natural Egyptian phrasing, colloquial contractions, informal grammar, names, regional pronunciation variation, and Arabic/English technical code-switching. Technical terms may remain in English where that is clearer or customary; the assistant should adapt naturally rather than translate every term literally.

Voice delivery target: cinematic, composed, confident, warm, and clear. Cinematic delivery must never reduce intelligibility, conceal uncertainty, or create false authority. The user should be able to change voice settings later without splitting identity or memory.

## 4. Audio pipeline

The logical pipeline is:
- local wake-word detector;
- microphone/device discovery and permission state;
- voice activity detection and endpointing;
- streaming or chunked speech recognition;
- language and code-switch handling;
- dialogue/context resolution;
- response planning;
- speech synthesis;
- playback, interruption, and barge-in handling;
- telemetry and quality evaluation.

Each stage has an explicit state, timeout, error contract, cancellation behavior, and privacy classification. A failed stage must not silently fall through to an unsafe execution path.

Wake-word detection is local by approved decision. Audio must not be streamed to an external service before the configured capture and disclosure rules permit it. The system must distinguish wake-word audio, active user utterance, retained transcript, derived embeddings, and diagnostic telemetry as separate data classes.

## 5. Dialogue behavior

JARVIS should:
- remember the current conversational objective and relevant approved context;
- resolve pronouns and references only when confidence and provenance are adequate;
- ask one useful clarification when a material detail is missing;
- summarize complex plans in speech-first language and offer a detailed workspace when useful;
- support interruption, correction, backtracking, cancellation, and topic switching;
- state what it knows, what it infers, and what remains uncertain;
- avoid repeating long context unless the user requests it;
- adapt technical vocabulary to the user's language without changing technical meaning.

JARVIS must not:
- treat every utterance as a command;
- interpret silence, “okay” in an unrelated context, or inferred enthusiasm as approval;
- claim that work has started before an approved execution has actually started;
- claim completion before verification;
- conceal an external provider, data transfer, cost, or permission boundary.

## 6. Approval semantics

Approval is bound to a proposal version and includes action, target, scope, limits, data exposure, tools/agents, resource budget, and expiry or revocation conditions. If scope, target, tool, data class, budget, or expected effect materially changes, approval is invalidated and must be requested again. Approval to design a project is not approval to implement it. Approval to implement one work package is not blanket approval for future packages.

## 7. Conversation and work surfaces

The conversational voice interface remains the primary relationship surface. Supporting surfaces include:
- Idea Workspace for collaborative concept/design refinement;
- project and mission views for approved work;
- JARVIS City for spatial exploration and runtime projection;
- contextual dashboards for a requested building, project, factory, agent, or system;
- governance and audit views for approvals, permissions, and operational evidence.

These surfaces complement speech; they must not force the user into text-heavy command management during ordinary conversation.

## 8. Failure and degraded modes

If microphone access fails, provide a clear explanation and available alternative input. If STT confidence is insufficient, ask for repetition or confirmation rather than inventing intent. If TTS fails, preserve the response in the available channel. If the network is unavailable, clearly state which local capabilities remain available. If a model/provider is unavailable, do not silently route sensitive data to another provider. If the runtime is unavailable, the UI must not create a competing second authority.

## 9. Acceptance criteria

A release candidate must demonstrate:
- Egyptian Arabic utterances with code-switching across multiple speakers/noise conditions in a consented benchmark;
- correct distinction between conversational exploration and execution intent;
- barge-in, interruption, correction, cancellation, and context recovery;
- explicit approval binding and invalidation after scope changes;
- no audio egress before the configured gate;
- understandable degraded behavior with microphone/network/model failures;
- accurate spoken uncertainty and no false completion claims;
- parity of essential workflows through accessible non-voice alternatives.

Metrics must include word/semantic error, intent classification precision/recall, endpointing latency, turn latency, interruption recovery, task success, false activation, false execution, user correction rate, and privacy-policy violations. Thresholds must be set from measured baselines and approved before release; do not invent benchmark scores.

## 10. Dependencies and ownership

Depends on local wake/audio privacy, voice runtime state machine, identity/persona governance, context continuity, policy/approval, model gateway, accessibility, observability, and resource scheduler. Experience owns dialogue behavior; runtime owns audio state; governance owns authorization; no one component may bypass the others.
