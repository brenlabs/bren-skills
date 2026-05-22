# Install on Codex

Codex doesn't have a plugin install command equivalent to Claude Code's,
but it does load skill-style markdown from `~/.codex/skills/`. Drop the
skill files in by hand.

The slash commands (`/bren-run`, etc.) are Claude-Code-specific and **don't
apply** here — you'll drive brenlabs through the skills + plain prompts.

## Install

```bash
mkdir -p ~/.codex/skills/bren-runs ~/.codex/skills/bren-authoring
curl -sS https://raw.githubusercontent.com/brenlabs/bren-skills/main/skills/bren-runs/SKILL.md \
  -o ~/.codex/skills/bren-runs/SKILL.md
curl -sS https://raw.githubusercontent.com/brenlabs/bren-skills/main/skills/bren-authoring/SKILL.md \
  -o ~/.codex/skills/bren-authoring/SKILL.md
```

## Set credentials

```bash
export BREN_API_TOKEN="brn_live_..."
export BREN_ORG="org_..."
```

## Verify

Start a Codex session and ask:

> Show me my last 10 brenlabs runs.

The agent should consult the `bren-runs` skill and curl
`api.bren.run/v1/runs?limit=10`.

## Caveats

- Codex's skill activation heuristics differ from Claude Code's. If the
  agent doesn't pick up the skill, mention it explicitly in your prompt:
  *"Use the bren-runs skill to..."*.
- No live plugin update path — `git pull` this repo and re-run the
  install snippet to refresh.
