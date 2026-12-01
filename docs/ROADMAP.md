# Roadmap

All items begin as **Proposed** unless a test log explicitly upgrades the status.

## Phase 0 — Repository and feasibility

- [x] Create GitHub repository.
- [x] Establish product scope and canonical handoff.
- [x] Audit actual phone/Termux development environment.
- [x] Confirm SDK directory, API 35 platform, Build Tools folders, command-line tools, Java, and Gradle versions.
- [x] Identify bundled `aapt2` and `adb` as x86-64 ELF binaries on an ARM64 phone.
- [x] Research public ARM64 Termux AAPT2/toolchain candidates and their licenses.
- [ ] Check for already-installed Termux-native tools and package availability.
- [ ] Select and verify compatible ARM64 resource/build/signing tools.
- [ ] Verify reproducible APK build and signing on-device.
- [ ] Research app-container runtime candidates and licenses.
- [ ] Choose a candidate only after compatibility and buildability review.

## Phase 1 — Runtime proof of concept

- [ ] Build minimal host shell.
- [ ] Import and run a harmless test APK internally.
- [ ] Verify two isolated guest instances.
- [ ] Verify host survives guest crash.
- [ ] Measure RAM, CPU, startup time, and stability on target phone.
- [ ] Document limitations and security boundaries.

**Exit gate:** no provider integration until the runtime passes the harmless-app tests.

## Phase 2 — Fusion chat shell

- [ ] Native Compose app shell.
- [ ] Unified chat UI.
- [ ] Local conversation/project persistence.
- [ ] Agent and provider-slot registry.
- [ ] Stop/pause/retry controls.
- [ ] Checkpoint and audit model.

## Phase 3 — First provider adapter

- [ ] Select one provider for the first compatibility test.
- [ ] User signs in through legitimate provider flow.
- [ ] Submit one prompt and read one response through a tested adapter.
- [ ] Detect errors, interruptions, challenges, and rate limits.
- [ ] Verify no credentials are collected or logged.

## Phase 4 — Multi-agent orchestration

- [ ] Two independent agent sessions.
- [ ] Planner/researcher/critic workflow.
- [ ] Bounded critique and synthesis.
- [ ] Persistent task state and resumability.
- [ ] Add providers one at a time after compatibility tests.

## Phase 5 — Termux bridge

- [ ] Inspect current Termux installation and supported IPC.
- [ ] Design authenticated bridge.
- [ ] Implement safe read-only tool first.
- [ ] Add allowlisted commands and approvals.
- [ ] Test failure, timeout, output truncation, and emergency stop.

## Later phases (out of initial scope)

- Phone-to-phone collaboration.
- PC workers.
- Authenticated local network and optional remote relay.
- Distributed task queue and device capability registry.

Do not begin later phases before the Android single-device product is stable.
