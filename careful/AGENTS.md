# AGENTS.md

## Scope
Applies to all files under `/Users/j.leung/workspace/code/agentic-ai-workflow/gstack/careful`.

## Tech Stack & Entry Points
- Stack: Shell scripting plus generated skill markdown.
- Primary entry points:
  - `careful/SKILL.md.tmpl`
  - `careful/SKILL.md`
  - `careful/bin/check-careful.sh`

## Local Commands
- `dev`: `TODO(dev_command)`
- `lint`: `shellcheck careful/bin/check-careful.sh`
- `typecheck`: `TODO(typecheck_command)`
- `test`: `TODO(test_command)`
- `build`: `TODO(build_command)`

## Implementation Rules
- Keep warning behavior advisory-only unless explicitly asked to enforce hard blocks.
- Maintain parity between `SKILL.md.tmpl` and generated `SKILL.md` after template changes.
- Avoid broad command pattern matching that could create false positives.
- Keep shell scripts POSIX-safe where feasible.

## Validation Checklist
- Run `shellcheck careful/bin/check-careful.sh` after shell edits.
- Regenerate skill docs when template text changes.
- Verify warning examples remain accurate for destructive command patterns.
- Record any unrun checks with reason before handoff.
