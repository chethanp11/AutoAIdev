# 00 Design Update

## Purpose
Interpret `intent/*` and `dev_log/*` into concrete design updates before any baseline sync or implementation work.

## Read first
- `intent/product-intent.md`
- `intent/constraints-intent.md`
- `intent/iteration-intent.md`
- `intent/feedback-intent.md`
- `dev_log/change-log.md`
- `dev_log/deviations-log.md`
- `dev_log/issue-log.md`
- `dev_log/feedback-log.md`
- `dev_log/validation-log.md`

## Update
- `design/system-design.md`
- `design/architecture.md`
- `design/acceptance-criteria.md`
- `design/build-scope.md`
- `design/api-contracts.md`
- `design/data-models.md`
- `design/ai-behavior-spec.md`
- `design/eval-plan.md`
- `design/ux-flows.md`
- `design/open-questions.md`
- `design/change-history.md`
- `design/versions/*` as needed
- `src/README.md` and `src/docs/` only if the project description or functionality needs to be reflected there
- `dev_log/change-log.md` when design updates are made
- `dev_log/decision-log.md` when design tradeoffs are made
- `dev_log/deviations-log.md` when the design update resolves or introduces a mismatch
- `dev_log/issue-log.md` when the design update exposes a gap or blocker

## Checklist
1. Read the current human intent and current operational evidence.
2. Identify what the design should become before baseline sync begins.
3. Convert intent and log signals into concrete design edits, not vague notes.
4. Capture unresolved questions in `design/open-questions.md`.
5. Update design traceability implications if the design changes.
6. Record the resulting design change, decision, or gap in `dev_log/*` through the appropriate log file.

## Stop conditions
- Intent is too vague to translate into design
- Log evidence contradicts the intended direction and cannot be resolved safely
- Required design changes would exceed the current iteration without approval

## Done when
- The design update plan is explicit
- Required design files are updated or queued
- The related design changes are recorded in `dev_log/*`
- Baseline sync can start against the updated design
