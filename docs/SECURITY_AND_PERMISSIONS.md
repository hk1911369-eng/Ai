# Security and Permissions

## Threat model

Fusion handles private conversations, provider sign-in contexts, local project files, and potentially shell execution. Guest apps and model outputs are untrusted. A virtualization runtime adds a significant attack surface.

## Credential rules

- Never ask the user to paste provider passwords into Fusion.
- Never scrape or export cookies, refresh tokens, auth headers, or session databases.
- Use provider-controlled login.
- Keep secrets out of logs, screenshots, crash reports, GitHub, and ordinary database rows.
- If a future integration genuinely needs a secret, use Android Keystore-backed protection and explain the purpose.

## Guest isolation

The runtime must be assessed for:
- Guest file/data separation.
- Process separation and host boundary.
- Intent and content-provider routing.
- Native-code and JNI attack surface.
- IPC authentication.
- Permission mediation.
- Network isolation and certificate validation.
- Runtime update integrity.

Do not call the guest runtime a security boundary until independently reviewed and tested.

## Permissions

Request only when a feature is used and explain why:
- Accessibility: only if required for permitted UI automation and with a clear user-facing explanation.
- Shizuku/ADB: only if a proven operation requires it; it does not grant universal access or remove sandbox boundaries.
- Notifications: only if Fusion needs to display its own notifications.
- Files/media: use Android's scoped pickers where possible.
- Microphone/camera: only for an explicit feature.
- Network: normal app network access, with secure transport.

Do not request broad permissions just in case.

## Tool execution safety

AI-generated commands are untrusted. The Termux bridge must:
- Use a narrow authenticated IPC protocol.
- Prefer structured tool operations over raw shell.
- Enforce command and path allowlists.
- Reject shell metacharacter injection and unsafe expansions.
- Preview potentially destructive commands.
- Require explicit approval for deletion, credential access, package installation, network changes, external deployment, or account/security changes.
- Apply time/output limits and log exit status.
- Support immediate stop and revocation.

## User control

The user can pause orchestration, revoke a provider slot, stop a guest app, disable automation, inspect approvals, and delete local Fusion data.
