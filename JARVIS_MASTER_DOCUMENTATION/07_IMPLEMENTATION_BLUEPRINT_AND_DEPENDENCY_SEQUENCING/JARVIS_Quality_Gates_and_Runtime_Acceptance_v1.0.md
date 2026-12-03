# Quality Gates and Runtime Acceptance v1.0

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

Gate families: source/baseline integrity; unit/contract; integration; security; privacy; resource/performance; accessibility; runtime lifecycle; recovery; user acceptance.

Runtime acceptance covers single-instance startup, UI attach/reconnect, local wake availability after logon, no automatic UI opening, voice interruption, approval denial, agent cancellation, provider outage, audit continuity, memory isolation, disk pressure, and restart reconciliation.

Each report records exact build, environment, test selection, commands, pass/fail/skip counts, evidence artifacts, limitations, and human decision. No partial suite is described as full-suite green.
