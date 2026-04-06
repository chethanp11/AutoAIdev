# Data Models

This file is system-generated from intent and iteration workflow. Do not edit directly.

## Purpose
Document the canonical data structures used across the copied project. This file should describe stable schemas, not transient local variables.

## Intent sources
- `intent/product-intent.md`
- `intent/constraints-intent.md`
- `intent/iteration-intent.md`

## Rules
- Each shared model gets a `DATA-*` ID.
- Reference `API-*` when a model crosses an interface boundary.
- Mark fields that are optional, sensitive, generated, or audit-critical.
- If a model stores AI outputs or tool traces, include provenance fields.

## Model catalog
| ID | Model | Purpose | Key fields | Linked IDs |
| --- | --- | --- | --- | --- |
| `DATA-001` | `UserRequest` | `[normalized inbound request]` | `request_id`, `user_input`, `context`, `trace_id` | `API-*`, `REQ-*` |
| `DATA-002` | `AIResponse` | `[final user-visible output]` | `response_id`, `content`, `structured_output`, `confidence`, `sources` | `AI-*`, `ACC-*` |
| `DATA-003` | `ToolInvocation` | `[tool call record]` | `tool_name`, `inputs`, `outputs`, `status`, `trace_id` | `ARCH-*`, `AI-*` |
| `DATA-004` | `EvaluationResult` | `[eval outcome record]` | `eval_id`, `scenario`, `result`, `evidence`, `notes` | `EVAL-*`, `DEV-*` |
| `DATA-005` | `FeedbackEntry` | `[manual review or user feedback]` | `feedback_id`, `source`, `classification`, `status`, `linked_ids` | `FB-*`, `DEV-*` |

## Per-model checklist
- Field name
- Type
- Required or optional
- Validation constraints
- Source of truth or generating component
- Retention or deletion rule if relevant

## Audit and privacy notes
- Identify which fields can be logged safely.
- Identify which fields must never be exposed to prompts or user-visible output.
- If the project handles sensitive data, define redaction or minimization rules here or link to the governing policy.

## Design rule
Keep models minimal, version-aware, and aligned with the actual system contracts. Do not use this file to describe implementation-only helper objects.
