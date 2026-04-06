# Architecture

This file is system-generated from intent and iteration workflow. Do not edit directly.

## Purpose
Translate `design/system-design.md` into components, interfaces, responsibilities, and operational boundaries.

## Intent sources
- `intent/product-intent.md`
- `intent/constraints-intent.md`
- `intent/iteration-intent.md`

## Scope of this file
- What components exist
- What each component owns
- How data and control move between components
- Where validation, logging, and failure handling occur
- What is intentionally deferred

## Architecture summary
- Runtime shape: `[single service / API plus worker / event-driven / client plus backend]`
- Primary execution path: `[short description]`
- Deployment assumptions: `[cloud, local, hybrid, internal-only]`
- Observability assumptions: `[logs, traces, metrics, eval store]`

## Component inventory
| ID | Component | Responsibility | Inputs | Outputs | Failure boundary |
| --- | --- | --- | --- | --- | --- |
| `ARCH-001` | `[Interface Layer]` | `[transport and request validation]` | `[request/event]` | `[normalized command]` | `[bad input, auth, quota]` |
| `ARCH-002` | `[AI Orchestrator]` | `[prompt assembly, routing, tool decisions]` | `[normalized command, context]` | `[model call plan, tool plan, refusal]` | `[unsupported scope, safety block]` |
| `ARCH-003` | `[Tool/Retrieval Layer]` | `[grounding, search, actions]` | `[tool requests]` | `[retrieved context, tool results]` | `[timeout, missing source, invalid tool output]` |
| `ARCH-004` | `[Service Layer]` | `[deterministic domain logic]` | `[validated inputs]` | `[business result]` | `[rule violation, state conflict]` |
| `ARCH-005` | `[Observability Layer]` | `[logs, traces, eval signals, audit data]` | `[events from all layers]` | `[debug and review evidence]` | `[missing telemetry]` |

## Data and control flow
1. `[Entry component]` validates and normalizes input.
2. `[Orchestrator]` evaluates scope, prompt mode, and whether tools or retrieval are allowed.
3. `[Tool/Retrieval layer]` returns bounded results with provenance metadata.
4. `[Service layer]` applies deterministic rules and state changes.
5. `[Response layer]` returns the final output and records audit information.

## Interface boundaries
- External interfaces must be documented in `design/api-contracts.md`.
- Shared schemas must be documented in `design/data-models.md`.
- Prompt and tool policies must be documented in `design/ai-behavior-spec.md`.

## Operational constraints
- Retry policy: `[allowed / disallowed / bounded retries]`
- Timeout policy: `[per tool call / per request]`
- State model: `[stateless / session-scoped / durable workflow state]`
- Secrets handling: `[where credentials live and what never enters prompts]`
- Human override path: `[how operators can inspect or correct behavior]`

## Architecture risks
- Prompt drift or uncontrolled tool use
- Weak source provenance or retrieval mismatch
- Hidden deterministic logic inside prompts
- Missing audit or replay data
- Coupling that prevents isolated testing
