# Architecture

## Overview

```text
┌──────────────────────────────────────────────────────────┐
│                       AI FUSION HOST                     │
│                                                          │
│  Unified Chat UI  |  Project Workspace  |  Agent Activity│
│                         │                                │
│                 Conversation Controller                 │
│                         │                                │
│       ┌─────────────────┼──────────────────┐             │
│       │                 │                  │             │
│  Agent Scheduler   Session Registry   Memory Store       │
│       │                 │                  │             │
│       └──────────────┬──┴──────────────────┘             │
│                      │                                   │
│             Provider Adapter Layer                       │
│       ┌──────────┬──────────┬──────────┬──────────┐       │
│       │ ChatGPT  │ Gemini   │ Claude   │ Copilot  │       │
│       │ Adapter  │ Adapter  │ Adapter  │ Adapter  │       │
│       └────┬─────┴────┬─────┴────┬─────┴────┬─────┘       │
│            │          │          │          │             │
│       ┌────▼──────────▼──────────▼──────────▼─────┐       │
│       │     GUEST APP RUNTIME / CONTAINER         │       │
│       │  Guest APKs, app instances, data spaces   │       │
│       │  Lifecycle, input, rendering, IPC         │       │
│       └───────────────────────────────────────────┘       │
│                                                          │
│  Local DB | Keystore | Permission Broker | Audit Log     │
│  Optional Termux Bridge (approval-gated)                 │
└──────────────────────────────────────────────────────────┘
```

This is a logical architecture. It is not proof that a particular runtime can host all target provider apps.

## Host application

Proposed native stack:
- Kotlin
- Jetpack Compose
- Room for structured local state
- Android Keystore for cryptographic key material
- WorkManager only for work that can legally/reliably run in Android background limits
- Coroutines/Flow for task and UI state
- A modular architecture with runtime interfaces, so a failed runtime candidate can be replaced without rewriting the chat product.

Do not lock the project to a runtime implementation until the proof of concept is complete.

## Runtime abstraction

Define a narrow interface before choosing the implementation:

- discoverCapabilities()
- importGuestPackage()
- createGuestInstance(packageId, slotId)
- launchGuest(instanceId)
- sendInput(instanceId, input)
- observeOutput(instanceId)
- pauseGuest(instanceId)
- stopGuest(instanceId)
- removeGuestInstance(instanceId)
- getResourceStats(instanceId)

The interface must expose capability limits and failures. It must not pretend every APK is supported.

## Provider adapter contract

Each adapter owns provider-specific interaction and compatibility behavior:
- validateInstallation()
- validateSignInState()
- selectSlot()
- submitPrompt()
- observeResponse()
- detectChallengeOrFailure()
- cancelOrStop()
- reportCapabilities()

An adapter may use an official supported interface where available, or UI interaction with a guest app where permitted. Do not scrape private endpoints, extract credentials, or defeat provider protections.

## Agent scheduler

A single scheduler owns task state and resource policy. It assigns tasks to slots based on user configuration, availability, and provider rules. It must not multiply quotas by rotating accounts to avoid limits.

For UI-driven guest apps, assume one visible/input focus at a time unless the runtime proves genuine multi-process concurrency and the device has adequate resources.

## Storage model (initial logical entities)

- Conversation
- ConversationMessage
- Project
- ProjectCheckpoint
- AgentDefinition
- AgentRun
- AgentMessage
- Provider
- ProviderSlot
- GuestPackage
- GuestInstance
- ApprovalRequest
- ToolExecution
- AuditEvent

Secrets are deliberately excluded from ordinary Room entities.

## Failure containment

A guest app crash must not crash the Fusion host. Use process boundaries and restartable state where supported. A provider adapter failure must not corrupt another provider's session. Persist checkpoints before long-running tasks and after each agent result.
