# [Project Name]

## Purpose
This is the README for the copied application. Replace the bracketed placeholders after copying the template.

## Application summary
- Product idea: `[one sentence]`
- Primary users: `[who uses it]`
- Core value: `[what the app helps them do]`
- Current version: `[Version]`

## Project docs
- Application purpose and functionality details live in `src/docs/`.
- This README should stay concise and point to the authoritative docs.

## Design rule
`src/` is system-managed and should implement behavior already defined in `design/`, which is itself generated from `intent/`. Do not let prompt text, tool policies, or fallback behavior live only in code if they materially affect user-visible behavior.

## Startup rule
- `src/` may be empty at the beginning of a copied project.
- Create scaffolding from design first.
- If components already exist, refactor them as needed to match design.
- Add new modules only when the design calls for them.

## Recommended structure
- `app/`: application entrypoints, transport layer wiring, and runtime bootstrapping.
- `agents/`: agent roles, planners, responders, or decision layers if the project truly uses them.
- `workflows/`: multi-step orchestration, state transitions, and long-running flows.
- `tools/`: side-effectful adapters for APIs, retrieval systems, files, or external actions.
- `services/`: deterministic domain logic that should not be hidden inside prompts.
- `models/`: typed request, response, event, and persistence schemas.
- `config/`: runtime configuration, environment loading, and feature flags.
- `utils/`: small shared helpers with low domain significance.

## Practical rules
- Humans should usually not edit `src/` directly in this template workflow; Codex should update it through intent-driven design work.
- Add folders only when the design requires them.
- Keep prompt-building logic close to the owning workflow or agent.
- Keep external side effects inside `tools/` or clearly named adapters.
- Put schemas that cross module boundaries in `models/`.
- Prefer comments that reference IDs such as `REQ-*` or `AI-*` over vague explanatory comments.
- Keep evaluation harnesses, fixtures, and benchmark data in `tests/`, not `src/`, unless they are shipped product features.
