# Change Log

## Purpose
Track meaningful changes to design, code, tests, evals, workflow, or template structure.

## Intent linkage
- Record when intent was interpreted into downstream changes.
- Link the relevant `intent/*` sections whenever a change originated from human direction.

## Entry template
- ID: `DEV-001`
- Date: `[YYYY-MM-DD]`
- Area: `design / code / test / eval / workflow / template`
- Change: `[what changed]`
- Reason: `[why it changed]`
- Linked IDs: `[REQ-xxx, ACC-xxx, ARCH-xxx, API-xxx, DATA-xxx, AI-xxx, TEST-xxx, EVAL-xxx, FB-xxx]`
- Intent sources: `[INT-PROD-xxx, INT-FB-xxx, INT-CON-xxx, INT-ITER-xxx]`

## Entries
- `DEV-001` | `2026-04-06` | `template` | Strengthened the repository into a more explicit design-driven AI application template with tighter traceability, workflow prompts, validation evidence, and copy-and-reuse guidance. | The original baseline was useful but too generic to consistently drive high-quality iterations. | `REQ-001`, `REQ-004`, `AI-004`, `EVAL-005` | `[intent not yet formalized at that stage]`
- `DEV-007` | `2026-04-06` | `template` | Introduced `intent/` as the single human-editable source of truth and updated guidance, workflow, design, tests, and logs to follow an intent -> design -> implementation -> validation loop. | The previous model still required humans to edit too many downstream artifacts directly. | `REQ-001`, `REQ-004`, `AI-001`, `EVAL-005` | `INT-PROD-*`, `INT-CON-*`, `INT-ITER-*`, `INT-FB-*`
