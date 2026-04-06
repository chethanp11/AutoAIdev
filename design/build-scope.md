# Build Scope

This file is system-generated from intent and iteration workflow. Do not edit directly.

## Purpose
Define the active version and iteration boundary. This file is the scope contract that prevents drift.

## Intent sources
- `intent/iteration-intent.md`
- `intent/product-intent.md`
- `intent/constraints-intent.md`
- `intent/feedback-intent.md` when feedback reprioritizes scope

## Current target
- Project: `[Project Name]`
- Version: `[Version]`
- Iteration: `[Iteration Name or Number]`
- Goal: `[one sentence]`
- Owner or primary collaborator: `[name or role]`

## In scope
- `[REQ-* / ACC-* / ARCH-* / AI-* items to be implemented now]`
- `[tests, evals, or docs that must change in the same iteration]`
- `[operational hardening needed to release this iteration]`

## Out of scope
- `[future versions or ideas that must not leak into this iteration]`
- `[known desirable behavior intentionally deferred]`
- `[performance, UX, or integration work deferred unless blocking]`

## Entry conditions
- Relevant design artifacts are present or explicitly marked incomplete.
- In-scope IDs exist or are being created in the same planning step.
- Tests and eval intent are known enough to define validation.

## Exit conditions
- Every in-scope requirement is linked to `ACC-*`.
- Validation work is defined for every acceptance item.
- Out-of-scope items are either deferred to backlog or called out in the next version brief.

## Dependencies and risks
- Required dependencies: `[services, model access, datasets, credentials, human reviewers]`
- Blocking open questions: `[DEV-* or linked open questions]`
- Risk notes: `[cost, latency, compliance, grounding, or workflow risks]`

## Change control
- Any scope change after implementation starts must be recorded in `dev_log/change-log.md`.
- If a new behavior appears during coding and is not already in scope, stop and decide whether it belongs in design or backlog.
