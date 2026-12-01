# Provider Integration

## Initial providers

- ChatGPT
- Google Gemini
- Anthropic Claude
- Microsoft Copilot

## Integration hierarchy

Prefer, in order:
1. Official provider-supported integration or API, only if available and within the user's cost constraints.
2. Genuine provider Android app running in the selected guest runtime, with user sign-in and permitted UI automation.
3. Provider's official web interface in a supported browser context, only if it meets product needs and provider policies.

Do not present an unofficial web wrapper as the provider's native app. Do not silently swap in a different model.

## Provider-specific adapters

Each provider has an independent adapter. It owns:
- Guest package/app identification.
- Supported sign-in-state detection without reading secrets.
- Slot selection.
- Prompt submission.
- Response boundary detection.
- Error, challenge, rate-limit, and interruption detection.
- Cancellation and recovery.
- Compatibility and capability reporting.

One adapter must not assume another provider's screen structure or interaction behavior.

## Account slots

A slot is a named local binding between a provider and an independently user-authenticated app/session context. The user may configure several slots. The UI must clearly show:
- Provider
- Slot label
- Signed-in / needs sign-in / unavailable state
- Last successful check
- Current task assignment
- Provider-reported limitation when visible

Fusion must not copy passwords, extract cookies, intercept authorization codes, or store raw session tokens. Sign-in is performed through provider-controlled screens and secure flows.

## Limits and policy

- Respect provider terms and usage limits.
- Detect and surface a rate-limit/usage-limit response.
- Do not automatically switch to another account to bypass a limit.
- Do not create accounts or identities automatically.
- Do not evade bot detection, CAPTCHA, integrity checks, or security challenges.
- A user may manually choose another independently available provider/slot for legitimate reasons, but the scheduler must not frame this as quota evasion.

## Concurrency

A unified conversation can coordinate several agents even if guest app interaction is serialized. Do not claim parallel inference merely because multiple account slots exist. True concurrency must be demonstrated with process and timing measurements. Start with safe sequential orchestration and bounded critique rounds.
