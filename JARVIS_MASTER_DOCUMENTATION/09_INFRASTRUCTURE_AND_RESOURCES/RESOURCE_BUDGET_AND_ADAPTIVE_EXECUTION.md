# Resource Budget and Adaptive Execution

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

Resource manager tracks CPU, RAM, disk, network, GPU if present, API quotas, tokens, worker time, energy, external cost, and human attention. It distinguishes measured values, estimates, reservations, and actual consumption.

Each mission declares resource envelope and stop conditions. Scheduler reserves headroom for OS, voice, and desktop responsiveness. Under pressure, reduce parallelism, pause background indexing, shorten context, defer nonurgent work, and lower visual effects. Do not silently route sensitive tasks to a different provider or reduce safety checks.

On constrained integrated-graphics systems, prefer lightweight voice/UI pipelines and optional visual complexity. Heavy local model runtimes remain deferred until measured hardware feasibility and explicit approval.
