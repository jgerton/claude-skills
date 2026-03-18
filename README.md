# Claude Code Skills

Open-source skills for Claude Code. Install them, use them, fork them.

## Skills

| Skill | What it does |
|-------|-------------|
| `market-researcher` | Market validation, competitive analysis, and positioning strategy using April Dunford, Rob Fitzpatrick, and Clayton Christensen methodologies |
| `ideation-expert` | Generate solution concepts from market gaps or stress-test an existing idea with skeptical analysis |

## Install

Clone the repo and point Claude Code at it:

```bash
git clone https://github.com/jgerton/claude-skills
claude --plugin-dir ./claude-skills
```

Or copy individual skills into your `~/.claude/skills/` directory:

```bash
git clone https://github.com/jgerton/claude-skills
cp -r claude-skills/market-researcher ~/.claude/skills/
cp -r claude-skills/ideation-expert ~/.claude/skills/
```

## Works With

These skills pair well with [brand-toolkit](https://github.com/jgerton/brand-toolkit), a Claude Code plugin for methodology-grounded brand building.

## License

MIT
