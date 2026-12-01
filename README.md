# AI Fusion

Android-first unified AI workspace. The user sees one chat interface; Fusion manages provider-specific app/session instances and agent collaboration internally.

## Product vision
- One unified chat surface with multiple collaborating AI participants.
- Initial providers: ChatGPT, Gemini, Claude, Microsoft Copilot.
- Configurable independent account/session slots.
- Focused internal app runtime for only the provider apps and tools required; not a full Android replacement.
- Local-first persistence, safe task execution, and a future Termux bridge.

## Technical reality
A launcher or WebView does not host genuine Android APKs. Hosting third-party APKs internally requires a compatible virtualization/container runtime. Compatibility with Android 17, Google Play services, login, notifications, native libraries, integrity checks, and provider terms must be tested. Fusion will not bypass Android security, authentication, or provider usage limits.

## Current status
- Repository: `hk1911369-eng/Ai`, public by user's choice.
- First target: one Android phone. PC-to-PC and multi-device networking are later phases.
- Target device: Motorola Edge 60 Pro, Android 17, ARM64, approximately 12 GB RAM; no PC.
- Latest Termux audit: Java 17, javac, Gradle installed; Python, Node.js, npm, Git, ADB, uv missing; approximately 52 GB free.
- OpenJarvis was deleted by the user and is explicitly excluded. Never reinstall, restore, preserve, or design around it.
- No Fusion app, runtime, provider adapter, or bridge has yet been built or device-tested.

## Start here
Read [HANDOFF.md](HANDOFF.md), then [docs/MASTER_SPEC.md](docs/MASTER_SPEC.md), [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md), [docs/RUNTIME_RESEARCH.md](docs/RUNTIME_RESEARCH.md), [docs/ROADMAP.md](docs/ROADMAP.md), and [docs/DECISIONS.md](docs/DECISIONS.md).

## Principles
Free-first; no mandatory paid APIs. No credential harvesting, quota evasion, or unsupported claims. Never commit secrets. Do not reinstall or use OpenJarvis. Make small, reversible, evidence-backed changes.
