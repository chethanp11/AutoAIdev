# Project Command Templates

Replace this file immediately after copying the template. Keep only the commands that actually apply to the project. Delete irrelevant stacks instead of leaving noisy placeholders behind.

## Environment
- Runtime: `[Python 3.12 / Node 22 / other]`
- Package manager: `[uv / pip / poetry / npm / pnpm / other]`
- Required services: `[database, vector store, local model runner, none]`
- Required env files or secrets: `[.env.local, cloud token, none]`

## Bootstrap
- Install dependencies: `[replace-with-project-command]`
- Sync local environment: `[replace-with-project-command]`
- Initialize dev data or fixtures: `[replace-with-project-command]`

## Run
- Start application locally: `[replace-with-project-command]`
- Start background worker or orchestrator: `[replace-with-project-command]`
- Start mock dependencies if needed: `[replace-with-project-command]`

## Quality
- Format: `[replace-with-project-command]`
- Lint: `[replace-with-project-command]`
- Typecheck: `[replace-with-project-command]`

## Validation
- Unit tests: `[replace-with-project-command]`
- Integration tests: `[replace-with-project-command]`
- E2E tests: `[replace-with-project-command]`
- Regression tests: `[replace-with-project-command]`
- Smoke checks: `[replace-with-project-command]`
- AI evals: `[replace-with-project-command]`

## Release
- Build artifact: `[replace-with-project-command]`
- Package or container build: `[replace-with-project-command]`
- Deploy preview or staging: `[replace-with-project-command]`

## Rules
- Every command in this file must run in the copied project or be removed.
- Keep command names stable so workflow prompts can reference them directly.
- When validation is split across multiple commands, preserve the execution order used for release readiness.
