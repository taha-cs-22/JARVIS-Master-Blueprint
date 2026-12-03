# Zero-Trust Agent & Tool Execution

**Document ID:** JVC-SGR-004 | **Status:** Design specification

## 1. Purpose

Ensure that agents and tools operate as untrusted or partially trusted components inside a controlled execution architecture. Reasoning capability does not imply operating-system authority.

## 2. Tool Broker as mandatory enforcement point

All side-effecting tools must be invoked through Tool Broker. The broker:
1. authenticates caller;
2. resolves tool identity and version;
3. validates input schema and size;
4. checks principal capabilities;
5. evaluates current policy;
6. validates approval if required;
7. reserves resources;
8. constructs a constrained execution envelope;
9. dispatches to an isolated adapter/worker;
10. validates output;
11. records audit and result;
12. reconciles uncertain outcomes.

Direct tool execution from a model or agent runtime is prohibited.

## 3. Tool risk metadata

Each tool declares:
- stable ID/version;
- read/write/delete/network/process capabilities;
- allowed resource roots and endpoints;
- data classes it may handle;
- side-effect and reversibility class;
- required approval class;
- timeout, rate and resource limits;
- output schema;
- audit fields;
- cancellation and compensation behavior.

## 4. Sandboxed execution

Where technically feasible, isolate workers with:
- restricted filesystem roots;
- no ambient administrator privileges;
- explicit environment variables;
- limited process creation;
- network deny-by-default;
- CPU, memory, time and output limits;
- temporary working directories;
- controlled artifact exchange;
- cleanup and post-run verification.

If the platform cannot enforce a requested isolation level, the tool must be unavailable or require a separately reviewed lower-risk alternative. Do not label a weakly isolated process “sandboxed”.

## 5. Command execution

Shell or process execution is especially high risk. Require an explicit command policy, executable allowlist where possible, argument validation, working-directory boundary, environment allowlist, output cap, timeout and process-tree cancellation. Avoid shell-string concatenation; use structured argument arrays.

## 6. File operations

Separate capabilities:
- list metadata;
- read;
- create;
- modify;
- rename/move;
- delete;
- change permissions.

Canonicalize paths and resolve symlinks before access. Enforce approved roots after resolution. Destructive operations require preview/diff, backup where feasible and explicit approval.

## 7. Network operations

Default deny for worker network access unless required. Allowlist destination, method, port and data class. Validate TLS and endpoint identity. Prevent access to local metadata endpoints and private network ranges unless explicitly required and approved. Limit response size and content types.

## 8. Agent output handling

Treat all generated tool arguments as proposals. Validate against schemas and policy. Treat tool output as untrusted. Never execute code embedded in a retrieved document or model response merely because it appears relevant.

## 9. Cancellation and cleanup

Workers receive cancellation signals and bounded grace periods. After termination, inspect child processes, temporary files, locks and external outcome. If cleanup cannot be verified, mark the environment as requiring recovery.

## 10. Acceptance criteria

- No agent can bypass Tool Broker.
- Workers cannot access undeclared filesystem roots.
- Network access is deny-by-default.
- Tool output is schema-validated and provenance-linked.
- Cancellation does not falsely imply rollback.
