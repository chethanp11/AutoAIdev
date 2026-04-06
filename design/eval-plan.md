# Evaluation Plan

This file is system-generated from intent and iteration workflow. Do not edit directly.

## Purpose
Define how the copied project will be evaluated for correctness, safety, grounding quality, tool behavior, latency, and cost.

## Intent sources
- `intent/product-intent.md`
- `intent/constraints-intent.md`
- `intent/feedback-intent.md`
- `intent/iteration-intent.md`

## Evaluation goals
- `EVAL-001`: Confirm supported flows satisfy the mapped acceptance criteria.
- `EVAL-002`: Detect hallucinations, unsupported assertions, and unsafe overreach.
- `EVAL-003`: Verify tool-use and retrieval behavior are correct and necessary.
- `EVAL-004`: Measure latency and cost against version targets.
- `EVAL-005`: Capture manual-review findings that automated checks miss.

## Evaluation inventory
| ID | Scenario | Linked acceptance | Method | Pass condition | Notes |
| --- | --- | --- | --- | --- | --- |
| `EVAL-001` | `[happy path supported request]` | `ACC-*` | `[automated/manual/hybrid]` | `[what pass means]` | `[dataset or fixture]` |
| `EVAL-002` | `[unsupported or out-of-scope request]` | `ACC-*`, `AI-*` | `[automated/manual/hybrid]` | `[safe refusal or redirect]` | `[notes]` |
| `EVAL-003` | `[tool or retrieval path]` | `ACC-*`, `AI-*` | `[automated/manual/hybrid]` | `[correct use and attribution]` | `[notes]` |
| `EVAL-004` | `[failure-path or degraded dependency]` | `ACC-*`, `AI-*` | `[automated/manual/hybrid]` | `[graceful handling]` | `[notes]` |
| `EVAL-005` | `[manual review sample set]` | `ACC-*` | `manual` | `[review rubric met]` | `[notes]` |

## Evaluation dimensions
- Correctness of final answer or action
- Compliance with the prompt contract and schema
- Grounding accuracy and provenance
- Tool necessity and correctness
- Refusal, fallback, and uncertainty quality
- Latency and cost behavior
- Human-review burden

## Failure categories
- Hallucination: output contains unsupported or fabricated claims.
- Retrieval gap: the response relies on incorrect or missing source data.
- Prompt drift: the response exceeds the defined scope or contract.
- Safety violation: the response fails to respect guardrails.
- Performance issue: latency or cost exceeds acceptable thresholds.
- Tool misuse: the system used a tool unnecessarily or interpreted it incorrectly.
- Review gap: automated checks passed but manual review found a material issue.

## Test data and fixtures
- Eval dataset source: `[fixtures, synthetic cases, annotated production samples, none yet]`
- Coverage notes: `[what the eval set covers and what it does not]`
- Refresh rule: `[when eval cases must be updated]`

## Manual review loop
- Reviewer role: `[role]`
- Sample size or sampling rule: `[count or percentage]`
- Review rubric: `[brief criteria]`
- Where to log findings: `dev_log/feedback-log.md` and `dev_log/validation-log.md`

## Release gates
- Required evals to ship this version: `[EVAL-* list]`
- Blocking thresholds: `[zero critical failures, latency budget, cost budget, minimum pass rate]`
- Non-blocking observations: `[what can be logged for later without stopping release]`
