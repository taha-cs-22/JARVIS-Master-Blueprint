# STT/TTS Evaluation and Selection Framework

**Status:** Engine selection intentionally open pending benchmark. **Implementation authorization:** None.

## 1. Purpose
Select speech recognition and synthesis components through reproducible evidence rather than brand preference or demo quality. The stack must support Egyptian Arabic, technical code-switching, acceptable latency, privacy and target hardware.

## 2. STT evaluation dimensions
Egyptian dialect word error rate and character error rate; technical vocabulary accuracy; Arabic-English mixed utterance accuracy; proper nouns/identifiers; punctuation/segmentation; streaming partial quality; endpointing latency; noise robustness; CPU/RAM/GPU; offline capability; license/distribution; privacy and retention.

## 3. TTS evaluation dimensions
Egyptian dialect naturalness; pronunciation; prosody/emotional appropriateness; English technical terms; number/path/acronym reading; streaming time-to-first-audio; synthesis speed/real-time factor; voice consistency; interruption/cancellation; CPU/RAM/GPU; offline capability; license/commercial terms; privacy and retention.

## 4. Benchmark corpus
Use user-approved recordings or carefully authored prompts. Include everyday Egyptian Arabic, fast colloquial speech, quiet/noisy environments, consented speaker variation, technical AI/software vocabulary, code-switching, paths/commands, numbers/dates/versions/IDs, long instructions, corrections, interrupted sentences and ambiguous names. Version the corpus and normalization policy. Never use private recordings without explicit consent.

## 5. Measurement protocol
For STT: run identical audio, preserve raw transcript, normalize only under documented rules, calculate WER/CER, manually score technical meaning, measure streaming/final latency, record resource use and repeat runs.
For TTS: use identical text prompts, score pronunciation/naturalness with a rubric, measure time-to-first-audio and real-time factor, test cancellation/barge-in, record resource use and repeat.

## 6. Suggested scoring
Initial guidance only; weights must be fixed before candidate comparison.

| Dimension | Suggested weight |
|---|---:|
| Egyptian Arabic quality | 25% |
| Technical/code-switching accuracy | 20% |
| Latency/responsiveness | 15% |
| Reliability/interruption | 10% |
| Privacy/data control | 10% |
| Local/offline capability | 10% |
| Resource footprint | 5% |
| License/maintainability | 5% |

A candidate failing a mandatory privacy, license or reliability gate cannot win through aggregate score.

## 7. Hard gates
Clear license/use rights; no undisclosed retention/training; acceptable privacy controls; no critical technical-term corruption; stable expected-load operation; TTS stream cancellation; and measured target-device compatibility.

## 8. Hybrid architecture
STT and TTS may use different providers. Local wake detection is mandatory. Local STT may be used where quality is sufficient; remote STT only for configured utterances and permitted data. Local TTS may support offline/privacy-sensitive use; remote TTS only when configured. Capability and provider mode must be visible; fallback cannot silently widen data transfer.

## 9. Candidate report
Record candidate/version/configuration, model/runtime, OS/hardware, corpus version, test date, WER/CER/human scores, latency percentiles, resource use, failure cases, privacy/license review, weighted score, hard-gate result, recommendation and uncertainty.

## 10. Acceptance
No STT/TTS technology is selected until benchmark, hard-gate review, target-device test and explicit product decision are complete.
