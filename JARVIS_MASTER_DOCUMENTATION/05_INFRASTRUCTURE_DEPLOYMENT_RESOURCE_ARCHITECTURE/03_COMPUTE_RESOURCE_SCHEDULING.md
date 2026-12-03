# Compute and Resource Scheduling

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

Track CPU, RAM, GPU/accelerator availability, storage, network, API quotas, tokens, agent time, energy, cost, and user attention. Measure rather than assume capacity.

Scheduler considers task priority, dependencies, estimated resource profile, latency, user-selected limits, and interactive workload. Bound concurrency, memory, context size, retries, and subprocess count. Reserve headroom for Windows and voice/UI responsiveness.

Degradation ladder: reduce concurrent agents → pause background indexing → shorten context → use lighter provider/profile → reduce visual effects → defer non-urgent tasks. Never silently change privacy class or delegate scope to fit capacity. Notify user when a task is paused or downgraded.
