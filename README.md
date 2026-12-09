# Claude Skills Library

Open-source Agent Skills for Claude — practical, tested, and short. Each skill is one folder with a `SKILL.md` file, following the [Agent Skills standard](https://agentskills.io) (originally from Anthropic).

No build step. No SDK. Copy a skill folder and Claude can use it.

## Skills

| Skill | What it does |
|---|---|
| [claude-prompt-optimizer](skills/claude-prompt-optimizer/) | Turns any vague, long, or generic prompt into a short, high-performing Claude prompt. Built on Anthropic's official prompting guidance + the Prompt Pyramid (Goal, Research, Interview, Example). |
| [claude-results-booster](skills/claude-results-booster/) | Makes any Claude answer much better before it is delivered: understand the real goal, draft, critique it like a reviewer, fix it, and deliver only the verified version. |
| [claude-max](skills/claude-max/) | **Flagship — both in one.** Optimizes the prompt first, then verifies the output before delivery. Install this one skill for the full workflow. |

More skills coming — each one solves one real job, with examples.

## Install

### Claude Code (recommended)

Copy the skill folder into your personal skills directory:

```bash
# macOS / Linux
cp -r skills/claude-max ~/.claude/skills/  # flagship: both skills in one
# or install one only:
# cp -r skills/claude-prompt-optimizer ~/.claude/skills/
# cp -r skills/claude-results-booster ~/.claude/skills/

# Or per-project (only this project, shared with the team via git)
cp -r skills/claude-prompt-optimizer .claude/skills/
```

Restart Claude Code, or run `/skills` to confirm it appears. Then just ask in plain words, e.g. "optimize this prompt".

### claude.ai (web / app)

1. Open Settings → Capabilities → Skills (or upload via the Skills section).
2. Upload the skill folder as a `.zip`, or paste the contents of `SKILL.md`.
3. Ask Claude to use it: "Use the prompt-optimizer skill on this prompt: ..."

### Other agents (Codex, Cursor, Copilot, Gemini CLI)

The Agent Skills format is cross-platform. Copy the same folder to the agent's skills directory (e.g. `.agents/skills/` or `~/.codex/skills/`). Check that agent's docs for the exact path.

## How a skill is built

```
skills/<skill-name>/
├── SKILL.md              # Required: name + description in frontmatter, then instructions
├── references/           # Optional: detail loaded only when needed
└── assets/               # Optional: templates, checklists
```

Rules we follow for every skill in this library:
- `SKILL.md` under 500 lines, instructions first, detail in `references/`.
- Name in kebab-case, matching the folder name.
- Description says what it does AND when to use it.
- Every claim about how Claude behaves is either from Anthropic's docs (linked in `references/`) or labelled as community practice.
- No invented performance percentages. No "200% better".

## Contributing

1. Fork the repo.
2. Add your skill under `skills/<your-skill-name>/` with a `SKILL.md` following the format above.
3. Add one row to the table in this README.
4. Open a pull request with one before/after example showing the skill working.

## License

MIT — see [LICENSE](LICENSE). Use it, fork it, sell work built with it. Attribution appreciated, not required.
