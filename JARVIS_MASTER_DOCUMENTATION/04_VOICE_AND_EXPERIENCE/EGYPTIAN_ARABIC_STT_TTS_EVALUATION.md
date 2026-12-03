# Egyptian Arabic STT/TTS Evaluation

**Status:** APPROVED DESIGN SCOPE. **Implementation authorization:** None.

## Language target
Egyptian Arabic is first-class, including colloquial vocabulary, code-switching, technical English terms, names, acronyms, and natural conversational rhythm. Avoid forcing Modern Standard Arabic where the user speaks Egyptian dialect.

## STT benchmark
Build a consented, locally stored test set covering male/female voice variation where volunteered, speed, pauses, noise, far-field audio, technical terms, Arabic/English switching, numbers, dates, names, and commands. Store consent and retention metadata.

Metrics: word error rate plus semantic intent accuracy, named-entity accuracy, command parameter accuracy, code-switch handling, latency, and confidence calibration. High-impact command accuracy is measured separately.

## TTS benchmark
Evaluate natural Egyptian pronunciation, intelligibility, prosody, technical-term handling, interruption latency, streaming, CPU/RAM, and voice consistency. Cinematic delivery means controlled, clear, expressive speech—not exaggerated theatricality.

## Selection
Compare candidate engines under identical recordings and hardware conditions. Consider faster-whisper and other candidates only after license, privacy, resource, and quality review. No vendor is selected by this document.

## Acceptance
Published benchmark protocol, reproducible results, error taxonomy, human listening review, and explicit limitations.
