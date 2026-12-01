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
- Storage: 221 GB total, 168 GB used, approximately 52 GB available.
- Termux has Java/javac 17.0.21.1 and Gradle 9.9.3.
- SDK at `$HOME/android-sdk`: API 35 platform, Build Tools 34.0.0/35.0.0, command-line tools 12.0.
- SDK manager runs but warns about SDK XML v4 versus supported v3.
- Critical blocker: bundled Build Tools `aapt2` and SDK `adb` both fail with `Exec format error`; SDK folders existing does not mean the Android build toolchain works on Termux.
- Python, Node.js, npm, Git, and uv are missing.
- OpenJarvis was deleted by the user and is explicitly excluded. Never reinstall, restore, preserve, or design around it.
- No Fusion app, runtime, provider adapter, or bridge has yet been built or device-tested.

## Start here
Read [HANDOFF.md](HANDOFF.md), then [docs/MASTER_SPEC.md](docs/MASTER_SPEC.md), [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md), [docs/RUNTIME_RESEARCH.md](docs/RUNTIME_RESEARCH.md), [docs/ROADMAP.md](docs/ROADMAP.md), [docs/DECISIONS.md](docs/DECISIONS.md), and [docs/TEST_LOG.md](docs/TEST_LOG.md).

## Principles
Free-first; no mandatory paid APIs. No credential harvesting, quota evasion, or unsupported claims. Never commit secrets. Do not reinstall or use OpenJarvis. Make small, reversible, evidence-backed changes.
