# Open Questions

This file is system-generated from intent and iteration workflow. Do not edit directly.

## Purpose
Track unresolved questions that block or materially affect design, implementation, testing, evaluation, or release readiness.

## Intent sources
- `intent/product-intent.md`
- `intent/constraints-intent.md`
- `intent/iteration-intent.md`
- `intent/feedback-intent.md`

## Rules
- Use `DEV-*` IDs so questions are traceable alongside other operational records.
- Mark blocking questions clearly.
- Link each question to the artifacts it could invalidate.
- Close the question only when the answer is reflected in design, tests, or logs.

## Question template
| ID | Area | Blocking | Question | Impact | Next step | Linked IDs | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `DEV-001` | `design` | `yes/no` | `[question]` | `[what it affects]` | `[decision, research, review]` | `REQ-*`, `AI-*`, `TEST-*` | `open/resolved` |

## Current-use note
If the question affects user-visible behavior, treat it as blocking until the design is updated or the scope is reduced.
