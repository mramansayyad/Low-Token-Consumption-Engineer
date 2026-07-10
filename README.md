# low-token-consumption-engineer

A Claude Skill that minimizes token usage across reasoning, code, research, and writing — **without compromising output quality**.

Efficiency is treated as a constraint, not a shortcut: the skill enforces a hard "quality floor" (never drop correctness, completeness, or safety-relevant caveats) and only optimizes *how* something is said, not *what* is said.

## Why

Long-running agentic sessions (hackathon build loops, multi-file coding, iterative research) burn tokens on:
- Restated instructions and redundant context
- Full-file rewrites where a diff would do
- Narrated reasoning ("First I will... then I will...")
- Filler, throat-clearing, and repeated summaries

This skill gives Claude a concrete playbook to cut that waste while keeping answers fully correct and complete.

## What's inside

```
low-token-consumption-engineer/
├── SKILL.md              # the skill itself (frontmatter + instructions)
├── examples/              # before/after examples per domain
│   ├── coding.md
│   ├── research.md
│   └── writing.md
├── CHANGELOG.md
└── LICENSE
```

## Install

### Claude.ai / Claude Desktop / Cowork
1. Download this repo (or just `SKILL.md`) as a `.skill` file.
2. Upload it via **Settings → Capabilities → Skills → Upload skill** (or drag it into a chat that supports skill installation).
3. Claude will consult it automatically whenever a task mentions token efficiency, cost optimization, large context, or long agentic loops — see the `description` field in `SKILL.md` for the exact triggers.

### Claude Code / self-hosted
Drop the folder into your skills directory (e.g. `.claude/skills/low-token-consumption-engineer/`) so `SKILL.md` is discoverable.

## Core rule

> If removing a token would remove information the task needs, don't remove it.

Full details, domain playbooks (coding / research / writing / agentic tool use), execution modes (FAST / BALANCED / EXPERT), and the pre-send self-check are in [`SKILL.md`](./SKILL.md).

## License

MIT — see [LICENSE](./LICENSE).

## Author

Aman Sayyad ([@mramansayyad](https://github.com/mramansayyad)) — Aman Tech Innovations.
