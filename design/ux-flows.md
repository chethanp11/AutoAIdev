# UX Flows

This file is system-generated from intent and iteration workflow. Do not edit directly.

## Purpose
Describe the main user and operator flows, including failure paths and manual intervention points.

## Intent sources
- `intent/product-intent.md`
- `intent/feedback-intent.md`
- `intent/iteration-intent.md`

## Rules
- Keep each flow tied to one primary user goal.
- Include at least one failure path where the AI cannot or should not continue.
- Link each flow to the relevant requirements and acceptance criteria.

## Flow template
| Flow | Primary actor | Trigger | Normal path | Failure or exception path | Human review point | Linked IDs |
| --- | --- | --- | --- | --- | --- | --- |
| `[Flow Name]` | `[user/operator/system]` | `[event]` | `[step summary]` | `[step summary]` | `[if any]` | `REQ-*`, `ACC-*`, `AI-*` |

## Required flows for most AI projects
- Primary supported task flow
- Unsupported or unsafe request flow
- Tool or retrieval-assisted flow
- Human correction or review flow
- System degradation or dependency failure flow

## Notes
- Keep step detail high enough that a tester could turn the flow into `TEST-*` or `EVAL-*` coverage.
- If a flow changes user-visible behavior, update acceptance criteria and traceability in the same pass.
