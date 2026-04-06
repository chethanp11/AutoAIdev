# Test Plan

## Purpose
Define how the current scope will be validated and which test layers are responsible for proving it.

## Planning rules
- Plan tests from intent-derived design, not from implementation convenience.
- Add a `TEST-*` row for each meaningful validation item.
- Link each `TEST-*` to `ACC-*` and any relevant `AI-*`, `API-*`, or `DATA-*` constraints.
- If the behavior cannot be proven well with ordinary tests, map it to `EVAL-*` and state the manual or hybrid review method.

## Validation inventory
| ID | Layer | Purpose | Linked IDs | Artifact or location | Owner |
| --- | --- | --- | --- | --- | --- |
| `TEST-001` | `unit` | Validate prompt or request normalization against the AI contract. | `ACC-001`, `AI-001` | `[test file or suite]` | `[role]` |
| `TEST-002` | `integration` | Verify tool, retrieval, or adapter interactions. | `ACC-002`, `ARCH-003`, `API-001` | `[test file or suite]` | `[role]` |
| `TEST-003` | `e2e` | Confirm the supported user flow from entry to final output. | `ACC-003`, `REQ-001` | `[test file or suite]` | `[role]` |
| `TEST-004` | `regression` | Guard against a known previously fixed defect. | `DEV-*`, `ACC-*` | `[test file or suite]` | `[role]` |

## Coverage checks
- Does each acceptance item have at least one proving artifact?
- Are failure paths tested as well as happy paths?
- Is at least one regression artifact added for each resolved major defect?
- Are eval-only behaviors clearly marked so they are not mistaken for unit-test coverage?
