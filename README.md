# AI Fusion

**AI Fusion** is an Android-first, single-device AI workspace intended to coordinate multiple independent AI provider sessions through one unified chat interface.

The first product is not a full Android replacement or a general-purpose virtual phone. It is a focused host app with a lightweight internal app runtime/workspace for only the provider clients and tools the project needs.

## Product vision

The user interacts with one Fusion chat interface. Behind that interface, Fusion manages provider-specific app/session instances (initial targets: ChatGPT, Gemini, Claude, and Microsoft Copilot), independent account slots, agent roles, collaboration, task execution, and durable project context.

The intended experience:
- One unified chat surface, with agents represented as participants.
- Multiple separately authenticated provider sessions, with configurable slots per provider.
- Provider-specific adapters; each adapter owns its own app/session interaction.
- Agents can critique, delegate, synthesize, and review one another's work.
- A focused internal runtime is investigated to host compatible Android APKs without requiring ordinary visible app switching.
- A safe execution bridge can connect approved tasks to Termux.
- Local-first storage and explicit permission/approval boundaries.

## Critical technical distinction

A custom launcher or WebView is **not** an Android app container. Running genuine third-party Android APKs inside Fusion requires a compatible virtualization/container runtime or another supported execution model. Android's own Virtualization Framework is restricted to privileged/preinstalled apps on normal production devices, so it is not automatically available to a regular third-party app.

The runtime must be proven on the actual target phone and against each target provider app. Compatibility, Google Play services, login, notifications, native libraries, integrity checks, provider terms, and Android version changes are test gates—not assumptions.

Fusion will not attempt to defeat Android security, hide automation from providers, bypass authentication, or evade usage limits. User-granted permissions do not remove Android's app sandbox.

## Current project status

- Repository created and confirmed: `hk1911369-eng/Ai`.
- Repository visibility: public (anyone can view repository contents; an obscure account name is not privacy).
- Product scope: Android phone first. PC-to-PC and multi-device networking are explicitly later phases.
- Implementation status: **not yet started or verified**. This repository currently establishes the specification and engineering handoff.
- Device target reported by user: Motorola Edge 60 Pro, Android 17, ARM64, about 12 GB RAM, no PC available for initial development.
- Termux exists from prior work. OpenJarvis is a separate project and must be preserved; it is not the intelligence source for Fusion.

## Start here

1. Read [HANDOFF.md](HANDOFF.md).
2. Read [docs/MASTER_SPEC.md](docs/MASTER_SPEC.md).
3. Read [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).
4. Read [docs/RUNTIME_RESEARCH.md](docs/RUNTIME_RESEARCH.md).
5. Check [docs/ROADMAP.md](docs/ROADMAP.md) and [docs/DECISIONS.md](docs/DECISIONS.md).

## Principles

- Free-first; no mandatory paid API keys.
- Use the actual consumer provider apps/sessions where technically and contractually supported; do not silently replace them with a weak local model.
- No password, cookie, or session-token harvesting.
- No quota/rate-limit evasion or fake identities.
- Never claim a feature works until it has been built and tested on-device.
- Preserve user data and existing Termux/OpenJarvis work.
- Prefer small, reversible changes and evidence-backed progress.
