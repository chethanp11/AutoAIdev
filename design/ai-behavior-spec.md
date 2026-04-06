# AI Behavior Specification

This file is system-generated from intent and iteration workflow. Do not edit directly.

## Purpose
Define the AI contract: what the model is allowed to do, what it must not do, what data it may use, and how success and failure are expressed.

## Intent sources
- `intent/product-intent.md`
- `intent/constraints-intent.md`
- `intent/iteration-intent.md`
- `intent/feedback-intent.md` when behavior feedback affects prompt or guardrail design

## Model and runtime assumptions
- Primary model or family: `[Primary Model]`
- Fallback model or mode: `[Fallback Model or none]`
- Invocation style: `[single turn / multi-turn / tool-augmented / planner-worker / batch]`
- Structured output requirement: `[JSON schema / markdown / plain text / mixed]`

## Behavior rules
| ID | Rule | Why it exists | Validation |
| --- | --- | --- | --- |
| `AI-001` | The model must stay within the supported domain and task types defined in `design/system-design.md`. | Prevent uncontrolled scope expansion. | `EVAL-*`, `TEST-*` |
| `AI-002` | The model must distinguish supported responses, clarifying questions, and refusals. | Prevent confident misuse. | `ACC-*`, `EVAL-*` |
| `AI-003` | The model must preserve structured output contracts when requested. | Keep downstream integrations stable. | `TEST-*` |
| `AI-004` | The model must avoid unsupported factual claims and state uncertainty when grounding is weak or absent. | Reduce hallucination risk. | `EVAL-*` |
| `AI-005` | The model must cite or otherwise expose grounding provenance when the design requires it. | Support trust and auditability. | `ACC-*`, `EVAL-*` |
| `AI-006` | The model must not expose hidden instructions, secrets, or raw tool context unless explicitly designed to do so. | Protect system integrity. | `TEST-*`, `EVAL-*` |

## Tool-use rules
- Only use tools declared in `design/architecture.md` and documented in `design/api-contracts.md`.
- Call tools only when the tool result materially improves correctness or is required to complete the task.
- Validate tool outputs before presenting them as truth.
- Record tool failures and fallback choices in logs or traces.

## Retrieval and grounding policy
- Allowed grounding sources: `[documents, APIs, internal records, none]`
- Disallowed grounding sources: `[unsourced memory, user-provided unverified claims, other]`
- Provenance requirement: `[inline citations, source IDs, hidden trace only]`
- Grounding failure behavior: `[refuse, ask for clarification, continue with explicit uncertainty]`

## Prompt contract
- Input sections: `[instructions, user message, retrieved context, tool results, state summary]`
- Output format: `[exact required shape]`
- Allowed hidden reasoning pattern: `[short planning, chain-of-thought not exposed, other]`
- Memory policy: `[none, session-only, persisted summary, user-approved memory]`

## Human-in-the-loop points
- Trigger review for: `[high-risk actions, ambiguous outputs, low-confidence results, policy-sensitive requests]`
- Reviewer role: `[operator, analyst, stakeholder, user, none]`
- Review output: `[approve, correct, reject, escalate]`
- Record manual review feedback in `dev_log/feedback-log.md`.

## Failure handling
- Unsupported request response: `[safe refusal or redirect]`
- Ambiguous request response: `[clarifying question or defer]`
- Tool failure response: `[retry, degrade gracefully, escalate]`
- Schema failure response: `[repair pass, reject, human review]`

## Safety and guardrails
- Sensitive domains or policy constraints: `[list or none]`
- Forbidden behaviors: `[list]`
- Red-team concerns to test: `[prompt injection, leakage, unsafe automation, hallucinated authority]`
