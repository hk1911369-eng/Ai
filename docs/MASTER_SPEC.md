# Master Product Specification

## 1. Product definition

AI Fusion is a focused Android host application that presents one unified AI conversation while coordinating multiple independent AI provider sessions and agents behind it. Its internal runtime is intended to contain only the provider apps/clients and helper components needed by Fusion—not a complete Android operating system.

The product must distinguish between:
1. **Host UI:** Fusion's own native interface.
2. **Guest runtime:** a virtualization/container layer capable of running supported Android APKs internally, if feasibility tests succeed.
3. **Provider clients:** genuine provider apps or supported provider interfaces running in the guest environment.
4. **Session/agent orchestration:** Fusion's own logic for accounts, roles, tasks, collaboration, memory, and review.

## 2. User experience

The user sees:
- A familiar single chat interface.
- A project/task workspace.
- A configurable list of provider agents and account slots.
- Agent activity and progress without exposing unnecessary guest-app complexity.
- Clear controls to pause, stop, approve, retry, and inspect work.
- Conversation history and durable project checkpoints.

The user should not need to manually copy prompts between provider apps during normal supported workflows. However, no invisible automation should be promised until a tested integration exists.

## 3. Providers and account slots

Initial provider families:
- ChatGPT
- Google Gemini
- Anthropic Claude
- Microsoft Copilot

Each provider has an adapter and zero or more user-configured slots. Example labels: ChatGPT 1, ChatGPT 2, Gemini 1. These labels are local organizational names, not new provider products or entitlements.

Requirements:
- User chooses which providers to configure and how many slots to create.
- Sign-in happens through legitimate provider authentication flows.
- Do not collect or store passwords, browser cookies, or raw session tokens.
- Store only the minimum non-secret metadata needed to identify a slot.
- Respect provider terms, account limits, anti-abuse controls, and rate limits.
- Do not use account rotation to evade limits.
- Distinguish true parallel execution from sequential UI automation.

## 4. Multi-agent behavior

Each agent has:
- Provider and account-slot binding.
- Role/instructions.
- Task assignment and context scope.
- Input/output records.
- State: queued, running, waiting, completed, failed, cancelled.
- A traceable message history.

Initial roles may include Planner, Researcher, Implementer, Critic, Verifier, and Synthesizer. Roles are configurable and are not tied permanently to one provider.

Orchestration flow:
1. Convert the user's request into a task.
2. Decide which agents are relevant.
3. Send bounded context to selected agents.
4. Collect outputs.
5. Allow critique/revision rounds within configured limits.
6. Verify claims and tool results.
7. Present one synthesized response with optional agent attribution.
8. Persist a checkpoint for continuation.

Avoid infinite agent loops. Use maximum rounds, token/context budgets where observable, timeouts, cancellation, and clear failure states.

## 5. Internal app runtime requirements

The runtime must be evaluated against:
- ARM64 and target Android version.
- Ability to import/install a guest APK without ordinary host installation.
- Separate guest app data and independent guest instances.
- Process/activity lifecycle.
- Input and rendering inside Fusion's controlled workspace.
- Network access and TLS.
- Google Play services/dependencies where required.
- Notifications and background restrictions.
- Files/media permissions.
- Native libraries and ABI support.
- Login and provider integrity/attestation compatibility.
- Resource consumption, stability, and security.
- License compatibility for a public repository and possible future distribution.

A runtime is not accepted merely because it displays an app icon or opens a demo APK. It must pass a compatibility test matrix.

## 6. Termux execution

Termux is a later integration within Phase 1, not the first dependency. It provides approved local development/tool commands and returns structured results to the correct task/agent.

Requirements:
- Explicit user-controlled pairing/enablement.
- Authenticated local bridge.
- Command allowlist and argument validation.
- Preview and approval for commands outside pre-approved safe classes.
- Working directory restrictions.
- Output size/time limits.
- stdout, stderr, exit code, and timeout reporting.
- Audit log and emergency stop.
- Never pass arbitrary model-generated shell text directly to a shell.

## 7. Persistence and privacy

Local-first data:
- Conversations and project checkpoints.
- Agent/task state.
- Provider slot labels and non-secret metadata.
- Runtime package metadata.
- Audit events and user approvals.

Protect local data with Android Keystore-backed encryption where appropriate. Do not sync secrets. Make data deletion/export understandable. No telemetry by default unless the user explicitly opts in.

## 8. Non-goals for initial release

- Full Android launcher or replacement OS.
- PC-to-PC or phone-to-phone mesh.
- Cloud-hosted agent backend as a requirement.
- Mandatory paid API subscriptions or API keys.
- Replacing provider models with a small local model.
- Circumventing Android sandbox protections or provider safeguards.
- Guaranteed support for every APK.

## 9. Acceptance criteria for first meaningful prototype

- Fusion opens on the target Android phone.
- User sees a unified chat shell.
- Runtime can launch a harmless test guest APK in an internal surface (if selected runtime is viable).
- Guest app state is isolated from host app state.
- Fusion can start, observe, stop, and recover a guest instance.
- No credentials are harvested.
- Resource usage and crash behavior are measured.
- All claims are recorded in TEST_LOG.md.
