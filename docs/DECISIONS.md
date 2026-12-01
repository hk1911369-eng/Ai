# Architecture Decision Record

## ADR-001 — Android is the first platform

**Status:** Accepted  
The first product target is one Android phone. Desktop and multi-device support are deferred.

## ADR-002 — One unified Fusion interface

**Status:** Accepted  
The user-facing product is one chat-style interface. Provider-specific app/session details are managed internally where technically feasible.

## ADR-003 — Focused internal app runtime, not a full Android desktop

**Status:** Accepted as product intent; implementation feasibility open.  
Fusion should contain only the apps and helper components required by the product. It is not intended to reproduce a full Android launcher or operating system. Genuine APK hosting still requires a compatible runtime.

## ADR-004 — Original provider intelligence

**Status:** Accepted  
Initial target providers are ChatGPT, Gemini, Claude, and Copilot. Do not replace them with a small local model. API use is optional and must not be a mandatory paid dependency.

## ADR-005 — Multiple account slots

**Status:** Accepted with policy constraints.  
The user may configure multiple independently authenticated slots. Slot count does not multiply quotas or authorize usage-limit evasion.

## ADR-006 — Termux is an execution backend

**Status:** Accepted, later implementation phase.  
Termux should receive approved structured tasks and return results. OpenJarvis has been deleted by the user and is excluded. No arbitrary model-generated shell execution.

## ADR-007 — Public repository

**Status:** Accepted by user.  
Repository `hk1911369-eng/Ai` is intentionally public to make selected sharing easy. Public means repository content is visible to anyone. Never commit secrets or personal data.

## ADR-008 — Multi-device networking is deferred

**Status:** Accepted.  
Phone-to-phone and PC-to-PC collaboration are later phases, not part of the first milestone.

## ADR-009 — SDK directory exists but bundled native tools are x86-64

**Status:** Confirmed by device test; remediation open.  
The user's Termux SDK directory contains API 35, Build Tools 34/35, platform-tools, and command-line tools 12.0. The ELF headers of bundled `aapt2` and `adb` identify x86-64 (`e_machine=0x003e`), while the phone is ARM64/aarch64. Both fail with Exec format Error. The next step is to use compatible ARM64 Termux tools, not to reinstall the same x86-64 binaries.

## ADR-010 — ARM64 Termux toolchain candidate research

**Status:** Investigating; no candidate installed or accepted.  
Public candidate projects include MIT `arriRgb31/aapt2-termux`, Apache-2.0 `amirghm/android-sdk-tools-arm64`, and GPL-3.0 `Xtratter/termux-android-build`. Do not run a full setup script or replace SDK binaries until dependencies, checksums, licenses, and compatibility with the existing API 35 / Gradle 9.9.3 / Java 17 environment are checked.
