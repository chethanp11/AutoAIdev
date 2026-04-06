# Decision Log

## Purpose
Record material decisions and tradeoffs that change design, validation, or workflow direction.

## Intent linkage
- Record how intent was interpreted when the translation into design was not obvious.

## Entry template
- ID: `DEV-001`
- Date: `[YYYY-MM-DD]`
- Decision: `[what was decided]`
- Context: `[why it was needed]`
- Alternatives considered: `[other viable choices]`
- Linked IDs: `[REQ-xxx, ARCH-xxx, AI-xxx, TEST-xxx, EVAL-xxx]`
- Intent sources: `[INT-PROD-xxx, INT-FB-xxx, INT-CON-xxx, INT-ITER-xxx]`

## Entries
- `DEV-004` | `2026-04-06` | Added `dev_log/validation-log.md` as a first-class artifact in the template. | Validation evidence was implied by workflow prompts but had no durable home. | Reusing `iteration-log.md` or `release-notes.md` would have mixed planning with evidence. | `REQ-004`, `EVAL-005` | `[intent not yet formalized at that stage]`
- `DEV-008` | `2026-04-06` | Established `intent/*` as the highest-precedence human input and treated downstream folders as system-managed outputs of the workflow. | The template needed a clearer separation between what humans express and what Codex operationalizes. | Keeping humans editing both intent and design directly would have preserved ambiguity and drift. | `REQ-001`, `ARCH-001`, `AI-001` | `INT-PROD-*`, `INT-CON-*`, `INT-ITER-*`, `INT-FB-*`
