# Iteration Log

## Purpose
Record each iteration's scope, status, and outcome at a high level.

## Intent linkage
- Record which intent sections were interpreted for the iteration.

## Entry template
- ID: `DEV-001`
- Date: `[YYYY-MM-DD]`
- Iteration: `[iteration number or name]`
- Summary: `[what was worked on]`
- Status: `[planned / in progress / done]`
- Linked IDs: `[REQ-xxx, ACC-xxx, TEST-xxx, EVAL-xxx, DEV-xxx]`
- Intent sources: `[INT-PROD-xxx, INT-FB-xxx, INT-CON-xxx, INT-ITER-xxx]`

## Entries
- `DEV-005` | `2026-04-06` | `Template hardening` | Strengthened the reusable AI application template across design, tests, logs, workflow prompts, skills, and Codex guidance. | `done` | `REQ-001`, `REQ-004`, `EVAL-005` | `[intent not yet formalized at that stage]`
- `DEV-009` | `2026-04-06` | `Intent-first template update` | Added the `intent/` folder and rewired the repository so humans primarily edit intent while the workflow updates design, tests, code, and logs. | `done` | `REQ-001`, `REQ-004`, `AI-001`, `DEV-007` | `INT-PROD-*`, `INT-CON-*`, `INT-ITER-*`, `INT-FB-*`
