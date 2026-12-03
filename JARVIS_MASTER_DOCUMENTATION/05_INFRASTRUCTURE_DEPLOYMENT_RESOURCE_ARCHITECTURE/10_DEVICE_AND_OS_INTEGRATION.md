# Device and OS Integration

**Status:** APPROVED DESIGN. **Implementation authorization:** None.

Integrations include microphone/speaker, hotkeys, notifications, files, window lifecycle, startup task, system resource sensors, and future trusted devices. Each integration declares permissions, data classes, failure modes, version compatibility, and revocation.

Device enrollment is explicit. Unknown/revoked devices cannot inherit session context. Clipboard, screen, microphone, and file access are purpose-limited and visible to the user. Accessibility APIs must be reviewed for privacy and least privilege.

Use existing desktop shell capabilities where safe; do not rewrite proven OS integration without baseline and dependency audit.
