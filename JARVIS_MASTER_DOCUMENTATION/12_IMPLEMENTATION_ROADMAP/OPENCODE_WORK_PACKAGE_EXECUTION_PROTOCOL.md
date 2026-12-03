# OpenCode Work Package Execution Protocol

**Status:** REQUIRED HANDOFF PROCESS. **Implementation authorization:** None.

## 1. Intake
Read Start Here, OpenCode contract/read order, current status, relevant ADRs, requirements, architecture, subsystem specification, acceptance catalog, and open decisions. Inspect actual source tree and current environment before proposing code.

## 2. Gap analysis
For each capability, compare documentation to current implementation: present, partial, absent, unsafe, or unknown. Cite exact source paths/symbols/tests. Do not infer implementation from a design document or a passing isolated test.

## 3. Proposal
Create a bounded work package with objective, exact paths, dependencies, reuse strategy, scope exclusions, data flows, permissions, resource budget, risks, tests, evidence, stop conditions, and rollback. Distinguish local-only work from external effects.

## 4. Approval
Wait for explicit user approval of the exact package. Approval does not transfer to a materially changed target, tool, destination, data class, budget, or action. No self-approval or inferred approval from silence.

## 5. Execution
Use small commits and isolated workspaces. Preserve working tree and user data. No broad process termination, machine-wide changes, credential disclosure, unapproved dependencies, external API use, or production deployment. Follow the active security/host safety gate.

## 6. Verification
Run the smallest relevant tests, then required integration/security/resource/accessibility suites. Record exact command, environment, counts, skips, failures, and artifact hashes. If a suite cannot run, report BLOCKED rather than assuming pass.

## 7. Handoff
Update implementation status, ADRs, manifest, changelog, traceability, tests, and rollback notes. Provide concise diff summary and unresolved risks. Do not declare release or deployment without explicit user approval.
