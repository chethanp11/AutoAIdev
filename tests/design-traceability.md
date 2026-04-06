# Design Traceability

## Purpose
Map intent, requirements, architecture constraints, AI rules, tests, evals, and feedback into one usable traceability view.

## Traceability matrix
| Intent sections | Requirement ID | Acceptance ID | Design constraints | Test IDs | Eval IDs | Feedback / issues | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `INT-PROD-*`, `INT-ITER-*` | `REQ-001` | `ACC-001` | `ARCH-001`, `AI-001` | `TEST-001`, `TEST-003` | `EVAL-001` | `FB-*`, `DEV-*` | `[supported flow coverage]` |
| `INT-PROD-*`, `INT-CON-*` | `REQ-002` | `ACC-002` | `AI-002`, `AI-004` | `TEST-002` | `EVAL-002` | `FB-*`, `DEV-*` | `[fallback or refusal coverage]` |
| `INT-PROD-*`, `INT-CON-*`, `INT-ITER-*` | `REQ-003` | `ACC-003` | `ARCH-003`, `API-001`, `DATA-003` | `TEST-002` | `EVAL-003` | `FB-*`, `DEV-*` | `[tool or retrieval coverage]` |
| `INT-CON-*`, `INT-FB-*`, `INT-ITER-*` | `REQ-004` | `ACC-004` | `ARCH-005`, `DATA-004`, `DATA-005` | `TEST-004` | `EVAL-005` | `FB-*`, `DEV-*` | `[auditability and manual review coverage]` |

## Guidelines
- Add a row for every new requirement and acceptance criterion.
- Keep `TEST-*`, `EVAL-*`, `FB-*`, and `DEV-*` references current.
- Use this document to find missing coverage before implementation is called complete.
- When a behavior is deliberately deferred, mark the gap instead of leaving the row incomplete.
