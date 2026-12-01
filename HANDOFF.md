# AI Fusion — Canonical Handoff

This is the required starting point for every future AI Fusion work session.

## User's intended product

Build an Android-first app called AI Fusion. Its visible interface is one unified AI chat/workspace. Behind that interface, Fusion should manage a small internal app environment capable of containing/running the specific provider apps or provider clients required by the product. The user does **not** want a full Android desktop/launcher or a complete virtual phone; that would be too heavy and unnecessary.

Initial provider targets: ChatGPT, Gemini, Claude, Microsoft Copilot. The user wants multiple independent account/session slots per provider (for example ChatGPT 1–6 and Gemini 1–6), with the number configurable. Separate agent instances should collaborate, critique, delegate, and return a coherent result in the single Fusion conversation.

The user's metaphor is an internal mini app environment: provider apps are managed inside Fusion and are not presented as ordinary Android apps the user must manually switch between. This is a focused runtime/container problem, not merely a UI problem.

## Scope boundary

**Phase 1:** one Android phone, one Fusion app, internal focused runtime feasibility, provider integration, unified chat, agent orchestration, persistence, and safe execution.

**Later only:** phone-to-phone, PC-to-PC, multi-device worker network, remote coordination. Do not divert initial implementation into these future phases.

## Device and development constraints

- Android is confirmed as the first platform.
- User reports Motorola Edge 60 Pro, Android 17, ARM64, about 12 GB RAM, no GPU, and no PC.
- Termux is already installed/used. Prior tool versions reported: Python 3.13.13, Node 24.17.0, npm 11.19.0, Git 2.54.0, uv 0.11.24. Re-audit before relying on them.
- Existing `~/OpenJarvis` must be preserved and not deleted or casually modified. User deleted the local Qwen model and does not want it reinstalled as Fusion's brain.
- The user dislikes repeated long command sequences. Ask for one focused diagnostic at a time.
- The user has prior Android app-cloning experience and mentioned Shizuku (spelling may have been “Suzuko”); verify installed tools rather than assuming.

## GitHub

- Repository: https://github.com/hk1911369-eng/Ai
- Full name: `hk1911369-eng/Ai`
- Visibility is public by user's choice. Explain accurately that public repository contents can be viewed by anyone; an obscure/private-feeling account does not make a public repository private.
- Never commit passwords, cookies, session tokens, API keys, private screenshots, or personally identifying device dumps.
- Keep this handoff updated whenever architecture, scope, status, or constraints change.

## Non-negotiable engineering honesty

- A launcher, WebView, or chat UI does not host genuine Android APKs.
- Running arbitrary third-party APKs inside a host app requires a real compatible virtualization/container runtime. Android's AVF/Microdroid API is restricted to privileged/preinstalled apps and is not a general route for ordinary third-party apps.
- Runtime compatibility must be tested with actual provider apps on the user's device/OS.
- App virtualization can break Play services, notifications, file access, native libraries, login, attestation/integrity checks, and provider policies. Never promise universal compatibility.
- Do not attempt to bypass Android security, authentication, provider protections, or rate/usage limits. Multiple accounts are not a license to evade quotas.
- User consent to permissions does not grant capabilities Android does not expose.
- Provider-specific automation adapters must be separate. Do not assume one AI model can operate another provider's UI correctly without a tested adapter.
- Do not store provider passwords or extract cookies/session tokens. User signs in through legitimate provider flows.
- Any shell command produced by an AI is untrusted input. Apply allowlists, sandboxing, preview, approvals, logs, and a hard stop.

## Required next steps

1. Confirm the repository documentation exists and keep this file canonical.
2. Complete runtime feasibility research and record licensing/compatibility risks.
3. Obtain the user's read-only Termux/device audit output before selecting the build toolchain.
4. Choose one runtime candidate for a small proof of concept; do not integrate it into a full app before it launches a harmless test APK.
5. Build the thinnest native Fusion shell and a single chat UI only after runtime direction is evidence-backed.
6. Test provider compatibility individually. Do not claim multi-account concurrency until measured.
7. Update `docs/TEST_LOG.md` with device, OS, build, exact steps, result, and limitations.

## Status vocabulary

Use only:
- **Proposed** — design idea not implemented.
- **Investigating** — research or prototype in progress.
- **Implemented** — code exists.
- **Tested** — test executed; specify environment.
- **Verified** — repeatable evidence supports the claim.

Do not fabricate progress or tests.
