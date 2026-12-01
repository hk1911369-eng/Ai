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
- Java and javac: OpenJDK 17.0.21.1.
- Gradle: 9.9.3.
- Android SDK directory: `$HOME/android-sdk`; `ANDROID_HOME=/data/data/com.termux/files/home/android-sdk`; `ANDROID_SDK_ROOT` is unset.
- Android platform API 35 is present (`platforms/android-35/android.jar` exists).
- Build Tools 34.0.0 and 35.0.0 directories are present.
- Command-line tools directory `cmdline-tools/latest` is present; `sdkmanager --version` runs and reports 12.0.
- SDK manager warns: it understands SDK XML only through version 3 but encountered version 4. This is a tooling-version compatibility warning; investigate before relying on package operations.
- `aapt2` from Build Tools 35.0.0 fails with `cannot execute binary file: Exec format error` in Termux.
- SDK `platform-tools/adb` fails with the same Exec format error.
- Therefore SDK directory contents exist, but the SDK is **not yet proven usable for building on Termux**. Host tools appear incompatible with the phone's execution environment; inspect their binary formats and find Android/Termux-compatible build tools.
- `apksigner` and `zipalign` files exist but have not been executed.
- Python, Node.js, npm, Git, and uv are missing. ADB command is not available because the bundled SDK ADB cannot execute.
- No `~/OpenJarvis`, `~/AI-Fusion`, or `~/Android` project directory was found.
- **OpenJarvis has been deleted and the user does not want it. Never reinstall, restore, preserve, or use it.** It is not part of AI Fusion.
- User prefers one focused diagnostic at a time, not repeated long command blocks. Terminal pastes have been mangled; keep commands short and separately executable.

## GitHub
Repository: https://github.com/hk1911369-eng/Ai  
Full name: `hk1911369-eng/Ai`  
Visibility: public by user's choice. Public repository content is visible to anyone. Never commit credentials, cookies, tokens, API keys, private screenshots, or personal device dumps.

## Engineering constraints
- Genuine APK hosting needs a compatible runtime; Android Virtualization Framework is not generally available to ordinary third-party apps as a universal guest-app container on production devices.
- Test actual target apps for Play services, login, notifications, native libraries, integrity checks, and provider policy compatibility.
- Do not bypass Android security, authentication, provider protections, or usage limits.
- Do not collect provider passwords or extract cookies/session tokens; user signs in through legitimate flows.
- Provider adapters must be separate and tested.
- AI-generated shell commands are untrusted: preview, allowlist, approval, logging, and emergency stop are required.

## Next actions
1. Investigate why SDK host binaries `aapt2` and `adb` cannot execute on Termux ARM64; inspect ELF formats and identify compatible alternatives.
2. Verify whether a minimal Android APK can be built and signed on-device using a supported Termux toolchain.
3. Research runtime candidates, buildability, compatibility, and licensing.
4. Choose one candidate only with evidence.
5. Build a minimal host proof of concept and run a harmless test APK internally.
6. Test provider apps individually only after runtime proof.
7. Keep [docs/TEST_LOG.md](docs/TEST_LOG.md) factual and current.

Use status labels accurately: Proposed, Investigating, Implemented, Tested (with environment), Verified (repeatable evidence). Never fabricate progress.
