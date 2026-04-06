# System Design

This file is system-generated from intent and iteration workflow. Do not edit directly.

## Purpose
Define what the copied project is trying to do, for whom, and under which high-level constraints. This file is the top-level behavioral design, not the component spec.

## Intent sources
- `intent/product-intent.md`
- `intent/constraints-intent.md`
- `intent/iteration-intent.md`
- `intent/feedback-intent.md` when behavior changes are driven by feedback

## Replace after copying
- Project: `[Project Name]`
- Target version: `[Version]`
- Primary user or operator: `[Primary User]`
- Primary interaction surface: `[Chat UI / API / agent runner / background workflow]`
- Authoritative sources: `[documents, systems, APIs, none]`

## Design principles
- Design governs user-visible behavior.
- Deterministic logic should stay deterministic; do not hide business rules inside prompts.
- AI behavior must be bounded by explicit contracts, fallback rules, and validation evidence.
- Human review points should be designed, not improvised.

## Problem statement
- Problem being solved: `[one paragraph]`
- Why AI is needed: `[classification, extraction, generation, planning, retrieval, multimodal processing, other]`
- What the system must not attempt in this version: `[non-goals]`

## System context
- Inputs: `[user requests, uploaded files, events, scheduled jobs]`
- Outputs: `[responses, actions, artifacts, status updates]`
- External dependencies: `[model provider, vector store, third-party APIs, internal services]`
- Human checkpoints: `[approval, correction, escalation, none]`

## Core requirements
| ID | Requirement | Why it matters | Linked artifacts |
| --- | --- | --- | --- |
| `REQ-001` | `[Primary supported capability]` | `[value delivered]` | `ACC-*`, `AI-*`, `TEST-*` |
| `REQ-002` | `[Safety, fallback, or guardrail requirement]` | `[risk avoided]` | `ACC-*`, `EVAL-*` |
| `REQ-003` | `[Grounding, tool, or workflow requirement]` | `[accuracy or reliability need]` | `ARCH-*`, `API-*`, `AI-*` |
| `REQ-004` | `[Auditability or observability requirement]` | `[operational need]` | `DATA-*`, `TEST-*`, `DEV-*` |

## End-to-end narrative
1. User or upstream system provides `[input type]`.
2. The system determines whether the request is supported, needs retrieval, needs tools, or should be refused.
3. The system produces `[response/action/artifact]` with `[sources/structured output/audit data]`.
4. The system records feedback, validation evidence, and any exceptional handling needed for later iterations.

## Cross-cutting constraints
- Allowed trust boundary: `[what the model may rely on]`
- Latency target: `[interactive / async / batch budget]`
- Cost boundary: `[per request / per job expectation]`
- Security or privacy constraints: `[PII, secrets, regulated data, none]`
- Versioning rule: behavior changes that affect users must be reflected in `design/change-history.md` and the relevant version brief
