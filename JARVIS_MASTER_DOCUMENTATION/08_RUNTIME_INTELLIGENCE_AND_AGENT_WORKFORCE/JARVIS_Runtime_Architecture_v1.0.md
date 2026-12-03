# JARVIS Runtime Architecture v1.0

**Status:** APPROVED DESIGN target. **Implementation authorization:** None.

Runtime is the authoritative owner of session, conversation, mission, work-package, agent, event, policy integration, and task state. Desktop is an attachable client; voice capture/playback is an adapter; worker processes are bounded execution environments.

Startup: per-user after-logon Scheduled Task; no pre-logon requirement; accepted 20-second delay; background runtime starts without opening UI. A single-instance guard prevents duplicate runtime. UI reconnect never creates a second state owner.

Control plane validates identity, scope, policy, approval, budget, and audit before action. Runtime states and interrupted executions are durable and reconciled before retry. Fail closed when policy/approval/audit is unavailable.
