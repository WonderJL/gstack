# AGENTS.md

## Scope
Applies to all files under `/Users/j.leung/workspace/code/agentic-ai-workflow/gstack/freeze`.

## Tech Stack & Entry Points
- Stack: Shell scripting plus generated skill markdown.
- Primary entry points:
  - `freeze/SKILL.md.tmpl`
  - `freeze/SKILL.md`
  - `freeze/bin/check-freeze.sh`

## Local Commands
- `dev`: `TODO(dev_command)`
- `lint`: `shellcheck freeze/bin/check-freeze.sh`
- `typecheck`: `TODO(typecheck_command)`
- `test`: `TODO(test_command)`
- `build`: `TODO(build_command)`

## Implementation Rules
- Enforce directory-lock behavior deterministically; no implicit path expansion rules.
- Keep path matching strict and explicit to prevent accidental over-blocking.
- Maintain parity between `SKILL.md.tmpl` and generated `SKILL.md` after template changes.
- Document behavior changes where users may need to reconfigure allowed paths.

## Validation Checklist
- Run `shellcheck freeze/bin/check-freeze.sh` after shell edits.
- Regenerate skill docs when template text changes.
- Verify lock/unlock examples align with implemented path checks.
- Record any unrun checks with reason before handoff.
