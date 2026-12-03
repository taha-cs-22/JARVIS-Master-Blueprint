# Incident Response and Emergency Controls

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

## Response stages
Detect → preserve evidence → assess scope/confidence → contain approved exact targets → eradicate only after validation → recover from trusted state → monitor → review lessons.

## Controls
Global pause for new missions; revoke a specific agent/tool/provider/device; disable a specific integration; isolate a worker; block external egress; invalidate sessions; freeze risky automation. Emergency controls must be narrow, auditable, and reversible where possible.

## Evidence
Record timestamps, source, hashes, process/service identity, observed behavior, confidence, and chain of custody. Avoid executing suspicious artifacts. Do not delete evidence before preservation. Avoid broad process kills or broad cleanup that destroys evidence.

## Human authority
High-impact containment and recovery actions require explicit user authorization unless a separately approved emergency policy defines exact triggers and scope. Incident analysis does not itself authorize changes. Security incident evidence stays out of the public/private design repository.
