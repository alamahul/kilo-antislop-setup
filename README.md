# Kilo Anti-Slop Setup

Agentic Kilo Code setup with anti-slop standards, agents, commands, and skills.

## Contents

- `kilo.json` — Kilo config (model, permissions, compaction)
- `AGENTS.md` — core anti-slop coding standards
- `.kilo/agent/` — `reviewer`, `planner` subagents
- `.kilo/command/` — `/review`, `/verify`
- `.kilo/skills/` — 7 antislop-ai skills

## Install

Copy this folder into a project, or install antislop skills:

```
npx skills add miqdadbadjuber/anti-slop --skill '*' --agent kilo -y --copy
```

## Usage

- `/review` — review uncommitted diff against AGENTS.md
- `/verify` — run lint, typecheck, tests
- Skills auto-load on new sessions

## License

MIT
