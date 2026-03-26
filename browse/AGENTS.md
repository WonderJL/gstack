# AGENTS.md

## Scope
Applies to all files under `/Users/j.leung/workspace/code/agentic-ai-workflow/gstack/browse`.

## Tech Stack & Entry Points
- Stack: TypeScript on Bun, Playwright runtime integration.
- Primary entry points:
  - `browse/src/cli.ts`
  - `browse/src/server.ts`
  - `browse/src/find-browse.ts`
- Build helper script: `browse/scripts/build-node-server.sh`.

## Local Commands
- `dev`: `bun run browse/src/cli.ts`
- `lint`: `TODO(lint_command)`
- `typecheck`: `TODO(typecheck_command)`
- `test`: `bun test browse/test/`
- `build`: `TODO(build_command)`

## Implementation Rules
- Keep browse behavior deterministic; avoid changing command output format unless explicitly requested.
- Preserve cross-host compatibility logic in `browse/src/platform.ts` and related path helpers.
- When changing browser automation paths, update nearby fixture coverage in `browse/test/fixtures/`.
- Prefer minimal deltas in command parsing/writing flows (`read-commands.ts`, `write-commands.ts`).

## Validation Checklist
- Run: `bun test browse/test/` for browse-scoped logic changes.
- If command behavior changes, verify CLI path via `bun run browse/src/cli.ts --help`.
- If build-path files changed, run `TODO(build_command)` and record results.
- Ensure any new behavior is reflected in tests/fixtures when applicable.
