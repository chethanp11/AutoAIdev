# API Contracts

This file is system-generated from intent and iteration workflow. Do not edit directly.

## Purpose
Define external and internal interface contracts. Use this file for API, event, queue, tool adapter, or structured prompt I/O contracts that other components depend on.

## Intent sources
- `intent/product-intent.md`
- `intent/constraints-intent.md`
- `intent/iteration-intent.md`

## Rules
- Each contract gets an `API-*` ID.
- Shared payload schemas should reference `DATA-*` definitions from `design/data-models.md`.
- Contracts that influence prompting or tool calls should also link to `AI-*`.
- Version breaking changes belong in `design/change-history.md` and the active version brief.

## Contract template
| ID | Interface | Purpose | Caller | Response or output | Failure modes | Linked IDs |
| --- | --- | --- | --- | --- | --- | --- |
| `API-001` | `[HTTP route / RPC / tool adapter / event]` | `[what it does]` | `[who calls it]` | `[shape or schema]` | `[timeout, validation, unsupported, unavailable]` | `REQ-*`, `ACC-*`, `DATA-*`, `AI-*` |

## Per-contract checklist
- Input fields and required validation
- Output fields and confidence or provenance expectations
- Authentication or authorization rules if applicable
- Idempotency expectations if side effects are possible
- Retry safety and timeout behavior
- Logging or audit requirements

## AI-specific contract notes
- Keep prompt-facing inputs structured whenever possible.
- Separate user content, system context, and tool results.
- If the contract returns model output, specify whether it must be plain text, structured JSON, citations, or an action plan.
