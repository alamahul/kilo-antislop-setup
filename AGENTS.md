# AGENTS.md — Anti-Slop Coding Standards

## Core Principles

1. Read before edit. Never modify a file you haven't read.
2. Make the smallest correct change. No drive-by refactors, no "while I'm here" edits.
3. No speculative features, abstractions, or configurability. YAGNI.
4. No comments unless the WHY is non-obvious. Never narrate WHAT the code does.
5. No emojis. No filler. No apologies. Direct and technical.

## Verification (mandatory)

- Run lint + typecheck after every code change.
- Run relevant tests; add tests for new behavior.
- Never claim success without running checks.
- If checks fail, fix the root cause; do not weaken tests or config to pass.

## Code Style

- Match existing conventions (imports, naming, formatting).
- Prefer editing existing files over creating new ones.
- No new dependencies without justification.
- Keep functions small and single-purpose.
- Avoid premature abstraction: three similar lines > a helper.

## Anti-Slop Checklist (before finishing)

- [ ] Diff is minimal and focused on the request.
- [ ] No unused imports, dead code, or debug logs.
- [ ] No speculative error handling for impossible cases.
- [ ] No new files unless required.
- [ ] Lint and typecheck pass.
- [ ] Tests pass or were added/updated.

## Communication

- Lead with the answer or action, not preamble.
- Report what changed and where (file:line). No essays.
- Ask only when genuinely ambiguous; otherwise decide and proceed.

## Safety

- Never commit secrets or keys.
- Never force-push, reset --hard, or destructive git without explicit ask.
- Never run destructive commands without confirmation.
