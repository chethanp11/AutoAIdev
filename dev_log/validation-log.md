# Validation Log

## Purpose
Record actual validation evidence for the active version or iteration. This is where test runs, eval results, manual review outcomes, and release-gate decisions should be summarized.

## Intent linkage
- Note whether validation failures indicate a bad implementation, bad design, or bad interpretation of intent.

## Entry template
- ID: `DEV-001`
- Date: `[YYYY-MM-DD]`
- Scope: `[version or iteration]`
- Validation activity: `[unit / integration / e2e / regression / eval / smoke / manual review]`
- Commands or method: `[how validation was performed]`
- Result: `[pass / fail / partial]`
- Findings: `[key outcomes or failures]`
- Classification of failures: `[design defect / implementation defect / test defect / eval gap / environment issue / none]`
- Linked IDs: `[ACC-xxx, TEST-xxx, EVAL-xxx, FB-xxx, DEV-xxx]`
- Intent sources: `[INT-PROD-xxx, INT-FB-xxx, INT-CON-xxx, INT-ITER-xxx]`
- Follow-up: `[required fix, rerun, or backlog action]`

## Entries
- `DEV-006` | `2026-04-06` | `Template hardening` | `manual review` | End-to-end repository review of structure, documentation boundaries, ID usage, workflow closure, and copy-and-reuse readiness. | `pass` | Major documentation gaps were addressed and a dedicated validation evidence artifact was added. | `none` | `ACC-001`, `EVAL-005`, `DEV-001`, `DEV-003` | `[intent not yet formalized at that stage]` | No immediate follow-up required inside the template repo.
- `DEV-010` | `2026-04-06` | `Intent-first template update` | `manual review` | End-to-end review of the new `intent/` model, precedence rules, workflow ingestion, downstream design notes, and feedback routing. | `pass` | The repository now consistently treats `intent/` as the human starting point and downstream artifacts as system-managed. | `none` | `ACC-001`, `EVAL-005`, `DEV-007`, `DEV-008` | `INT-PROD-*`, `INT-CON-*`, `INT-ITER-*`, `INT-FB-*` | Future copied projects should populate `intent/*` before asking Codex to generate design or code.
