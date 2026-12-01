# AI Fusion — Canonical Handoff

Read this first in every future AI Fusion session.

## Product
Build an Android-first app with one unified chat/workspace UI. Internally it should manage a focused app environment capable of hosting the specific provider apps/clients required. The user does not want a full Android desktop, launcher, or virtual phone.

Initial providers: ChatGPT, Gemini, Claude, Microsoft Copilot. The user wants configurable independent account/session slots and agents that collaborate, critique, delegate, and synthesize into one conversation.

This is a genuine runtime/container problem, not merely a chat UI. A launcher or WebView does not host arbitrary APKs. Do not claim that Android's sandbox disappears; research a compatible virtualization approach and test it on the actual phone.

## Scope
**Now:** one Android phone, runtime feasibility, provider integration, unified chat, agent orchestration, persistence, safe execution.
**Later:** phone-to-phone, PC-to-PC, multi-device network. Do not divert phase one into these.

## Device and Termux audit (2026-12-02)
- Motorola Edge 60 Pro; Android 17; ARM64/aarch64.
- Approximately 12 GB RAM; no PC.
- 221 GB total storage; 168 GB used; approximately 52 GB available.
- Java 17, javac, Gradle installed.
- Python, Node.js, npm, Git, ADB, and uv missing.
- Android SDK/platform-tools and Gradle version not yet checked.
- No `~/OpenJarvis`, `~/AI-Fusion`, or `~/Android` directory found.
- **OpenJarvis has been deleted and the user does not want it. Never reinstall, restore, preserve, or use it.** It is not part of AI Fusion.
- User prefers one focused diagnostic at a time, not repeated long command blocks.

## GitHub
Repository: https://github.com/hk1911369-eng/Ai  
Full name: `hk1911369-eng/Ai`  
Visibility: public by user's choice. Public repository content is visible to anyone. Never commit credentials, cookies, tokens, API keys, private screenshots, or personal device dumps.

## Engineering constraints
- Genuine APK hosting needs a compatible runtime; Android AVF is not generally available to ordinary third-party apps on production devices.
- Test actual target apps for Play services, login, notifications, native libraries, integrity checks, and provider policy compatibility.
- Do not bypass Android security, authentication, provider protections, or usage limits.
- Do not collect provider passwords or extract cookies/session tokens; user signs in through legitimate flows.
- Provider adapters must be separate and tested.
- AI-generated shell commands are untrusted: preview, allowlist, approval, logging, and emergency stop are required.

## Next actions
1. Verify Android SDK/platform-tools availability and Gradle version.
2. Research runtime candidates, buildability, compatibility, and licensing.
3. Choose one candidate only with evidence.
4. Build a minimal host proof of concept and run a harmless test APK internally.
5. Test provider apps individually only after runtime proof.
6. Keep [docs/TEST_LOG.md](docs/TEST_LOG.md) factual and current.

Use status labels accurately: Proposed, Investigating, Implemented, Tested (with environment), Verified (repeatable evidence). Never fabricate progress.
