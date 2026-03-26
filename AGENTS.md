# AGENTS.md

## Scope
This file governs repository-wide work in `/Users/j.leung/workspace/code/agentic-ai-workflow/gstack`.

## Repository Map
- `browse/`: Headless browser CLI/runtime and tests.
- `careful/`: Safety guard skill for destructive-command warnings.
- `freeze/`: Directory edit-lock safety skill.
- `.agents/skills/`: Canonical generated skill definitions.
- `scripts/`: Build, generation, and maintenance scripts.
- `test/`: Repository-level tests and evaluations.

## Global Engineering Rules
1. Safety: MUST NOT run destructive git commands (`git reset --hard`, `git checkout --`, force push) unless explicitly requested.
2. Scope: MUST only change files required for the task; do not refactor unrelated areas.
3. Validation: Before marking done, MUST run required checks for affected scope (lint/type/test).
4. Failures: If any required check fails, MUST report failing command and error summary; do not claim completion.
5. Style: MUST follow existing project patterns and naming conventions.
6. Docs: MUST update relevant docs when behavior/commands/config change.
7. Secrets: MUST NOT add secrets, tokens, or private keys to code, logs, or commits.
8. Reviewability: MUST keep changes minimal and explain file impact.
9. App-specific rules: MUST read and follow app-local `AGENTS.md` before editing files in that app.
10. Precedence: If root and app-local rules differ, app-local rule takes precedence for that app.

## Standard Commands
- `install`: `bun install`
- `lint`: `TODO(lint_command)`
- `typecheck`: `TODO(typecheck_command)`
- `test`: `bun test`
- `build`: `bun run build`

## App Routing Rules
When editing `browse/...`, read `/Users/j.leung/workspace/code/agentic-ai-workflow/gstack/browse/AGENTS.md` first.
When editing `careful/...`, read `/Users/j.leung/workspace/code/agentic-ai-workflow/gstack/careful/AGENTS.md` first.
When editing `freeze/...`, read `/Users/j.leung/workspace/code/agentic-ai-workflow/gstack/freeze/AGENTS.md` first.

## Completion Checklist
- Confirm scope is limited to task-relevant files.
- Run required validation commands for modified areas.
- Update docs/templates when behavior, commands, or generation rules changed.
- Summarize changed files and residual risks in the final handoff.
