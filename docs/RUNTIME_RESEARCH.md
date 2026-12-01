# Android Runtime Feasibility Research

**Status: Investigating. No runtime selected or tested on the user's phone.**

## Why this is the critical technical risk

The user wants provider apps to live inside Fusion's own focused app environment, while the user sees one Fusion chat interface. This requires more than a custom launcher, browser tab, or embedded WebView. If the target is to run original Android APKs as guest apps, Fusion needs a compatible app virtualization/container engine.

## Candidate landscape (initial desk research)

### VirtualApp forks

A maintained fork describes an Android app virtualization engine, multi-instance app cloning, ARM64 support, and no-root operation, but explicitly warns that it is unstable and not production-ready. Its documentation reports Android 11–16 port issues, including hidden API and ART-hook compatibility risks.

- https://github.com/ISEKHON/VirtualApp
- https://github.com/ISEKHON/VirtualApp/blob/main/docs/KNOWN-ISSUES.md
- https://github.com/ISEKHON/VirtualApp/blob/main/docs/ARCHITECTURE.md

This is a research candidate, not an approved dependency. Inspect source, buildability, license, security, current commits, Android 17 compatibility, and actual target-app behavior.

### VirtualXposed

- https://github.com/android-hacker/VirtualXposed

It is an established historical reference, but project age, Android compatibility, and licensing/commercial restrictions need careful review. Do not assume it is suitable for production or current Android.

### Android Virtualization Framework (AVF / Microdroid)

Official AOSP documentation says the framework APIs are System APIs and require the restricted MANAGE_VIRTUAL_MACHINE permission. They are not generally available to ordinary third-party apps on production devices. Therefore AVF is not a simple solution for Fusion as a normal installed app.

- https://android.googlesource.com/platform/packages/modules/Virtualization/+/HEAD/libs/framework-virtualization/README.md

### Other experimental containers

Recent small projects exist, but small commit history, native hooks, privileged assumptions, incomplete security review, and unknown app compatibility make them research leads only. No project should be integrated based on a README claim alone.

## Runtime selection gates

A candidate must pass all of these before adoption:
1. License is compatible with a public repository and intended distribution.
2. Reproducible build path can be executed with the user's phone-only development setup or another explicitly accepted build route.
3. Supports ARM64 and the user's Android release.
4. Runs an unmodified, harmless test APK in an internal Fusion-managed surface.
5. Provides separate guest data for two instances of a test app.
6. Guest crash does not crash host.
7. No root requirement unless user explicitly changes product constraints.
8. No hidden privileged access assumptions.
9. Security review of hooks, native code, IPC, and guest isolation.
10. Target provider apps can install, authenticate normally, render, access network, and retain sessions without unsupported workarounds.
11. Performance and memory usage are acceptable on the target phone.
12. Provider terms and app security controls are respected.

## Important limitations

- A virtualized app may detect the environment or refuse to run.
- Google Play services and Play Integrity may not work as expected.
- Notifications, file pickers, camera, microphone, deep links, WebAuthn/passkeys, and account sign-in may fail.
- Android updates can break hidden-API or ART-hook based virtualization.
- Running multiple heavy provider apps on a 12 GB phone may cause memory pressure and process eviction.
- Multiple guest account slots do not grant extra usage entitlements and must not be used to evade provider limits.

## Next experiment

Before writing the full app, build or adapt a minimal host proof-of-concept that imports and launches a harmless test APK inside a guest surface. Then test two isolated instances. Do not start by importing ChatGPT or any other account-bearing app. The harmless test isolates runtime feasibility from provider login and policy issues.
