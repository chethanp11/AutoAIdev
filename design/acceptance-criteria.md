# Acceptance Criteria

This file is system-generated from intent and iteration workflow. Do not edit directly.

## Purpose
Define what must be true for a scoped version or iteration to be considered acceptable.

## Intent sources
- `intent/product-intent.md`
- `intent/constraints-intent.md`
- `intent/iteration-intent.md`
- `intent/feedback-intent.md` when feedback changes acceptance expectations

## Rules
- Every `ACC-*` must map to at least one `REQ-*`.
- Every `ACC-*` must have a validation path through `TEST-*`, `EVAL-*`, or both.
- If acceptance depends on manual review, state the reviewer and pass condition explicitly.
- Acceptance criteria should describe observable behavior, not implementation preferences.

## Acceptance criteria template
| ID | Requirement | Criterion | Validation path | Notes |
| --- | --- | --- | --- | --- |
| `ACC-001` | `REQ-001` | `[observable outcome for supported flow]` | `TEST-001`, `EVAL-001` | `[optional notes]` |
| `ACC-002` | `REQ-002` | `[observable outcome for refusal or guardrail]` | `TEST-002`, `EVAL-002` | `[optional notes]` |
| `ACC-003` | `REQ-003` | `[observable outcome for tool or retrieval path]` | `TEST-002`, `EVAL-003` | `[optional notes]` |
| `ACC-004` | `REQ-004` | `[observable outcome for auditability or logging]` | `TEST-004` | `[optional notes]` |

## Acceptance quality checks
- Is the criterion observable from outside the implementation?
- Does it describe success and not merely effort?
- Is the validation method realistic for this version?
- Does it avoid bundling unrelated behaviors into one line?

## Update rule
Keep the authoritative cross-reference in `tests/design-traceability.md`. This file should focus on the criteria themselves, not become the full audit log.
