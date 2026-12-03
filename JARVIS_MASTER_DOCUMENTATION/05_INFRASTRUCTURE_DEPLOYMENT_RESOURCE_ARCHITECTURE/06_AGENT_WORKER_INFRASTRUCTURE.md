# Agent Worker Infrastructure

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

Worker profiles define isolation level, executable/runtime, filesystem mounts, network access, environment, credentials, CPU/RAM/time limits, concurrency, logs, and cleanup. Use separate processes/containers only when threat/resource isolation justifies cost.

Agents receive task-scoped inputs and outputs, not broad home-directory access. Network egress is denied unless required and approved. Worker cancellation, timeout, crash, and restart must map to explicit execution states. Preserve evidence while cleaning temporary data according to retention rules.
