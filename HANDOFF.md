# AI Fusion — Canonical Handoff

Read this first in every future AI Fusion session.

## Product
Build an Android-first app with one unified chat/workspace UI. Internally it should manage a focused app environment capable of hosting the specific provider apps/clients required. The user does not want a full Android desktop, launcher, or virtual phone.

Initial providers: ChatGPT, Gemini, Claude, Microsoft Copilot. The user wants configurable independent account/session slots and agents that collaborate, critique, delegate, and synthesize into one conversation.

This is a genuine runtime/container problem, not merely a chat UI. A launcher or WebView does not host arbitrary APKs. Do not claim that Android's sandbox disappears; research a compatible runtime and test it on the actual phone.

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
- sdkmanager warns it understands SDK XML only through version 3 but encountered version 4.
- **Confirmed architecture mismatch:** first 20 bytes of both SDK `aapt2` and `adb` show ELF64 little-endian, `e_machine=0x003e` (x86-64). The phone is ARM64. Both fail with `Exec format error`.
- **Native Termux AAPT2 is installed** at `/data/data/com.termux/files/usr/bin/aapt2`. User executed it without a subcommand; it returned its help/subcommand list. This proves it launches on-device, but its version has not yet been confirmed.
- Termux command discovery found no commands on PATH named `aapt`, `aidl`, `apksigner`, `zipalign`, or `adb`. Termux's command-not-found helper suggested package names: `aapt` (also provides zipalign per helper), `aidl`, `apksigner`, and `android-tools` (adb). These are suggestions only; none has been installed in this audit.
- The SDK `apksigner` and `zipalign` files exist but have not been executed; verify their format before use.
- ARM64 Termux-compatible AAPT2 alternatives exist in public projects. Research found: `arriRgb31/aapt2-termux` (MIT; ARM64 native Termux AAPT2, validated on Android 15) and `amirghm/android-sdk-tools-arm64` (Apache-2.0; ARM64 AOSP build tools, separate Termux/Bionic and Linux/glibc archives). These are candidates only, not installed or tested by this project.
- A phone-based setup script `Xtratter/termux-android-build` documents a Termux-native toolchain but is GPL-3.0 and its setup script may change packages, SDK, Gradle settings, and signing keystore. Do not run it wholesale; inspect first.
- Python, Node.js, npm, Git, and uv were reported missing in the earlier audit.
- No `~/OpenJarvis`, `~/AI-Fusion`, or `~/Android` project directory was found.
- **OpenJarvis has been deleted and the user does not want it. Never reinstall, restore, preserve, or use it.**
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
1. Run `aapt2 version` (no path needed; Termux resolves the native binary) and record the actual version.
2. Inspect SDK `apksigner` and `zipalign` formats without executing incompatible binaries.
3. Research Termux package metadata and dependency/architecture details for `apksigner`, `aidl`, `aapt`/zipalign, and `android-tools`; install only what is required after checking effects.
4. Configure Gradle to use the ARM64 AAPT2 only after confirming the selected Android Gradle Plugin supports the override; prove with a tiny APK build.
5. Verify reproducible APK build and signing on-device.
6. Research app-container runtime candidates, buildability, compatibility, and licenses.
7. Choose a runtime candidate only with evidence; build a harmless test APK proof before provider integration.

Use status labels accurately: Proposed, Investigating, Implemented, Tested (with environment), Verified (repeatable evidence). Never fabricate progress.
