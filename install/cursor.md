# Install on Cursor

Cursor consumes SKILL.md-style markdown via its `.cursor/skills/` directory
(per-workspace) or `~/.cursor/skills/` (global). This bundle drops in with
no transform.

## Install (global)

```bash
mkdir -p ~/.cursor/skills/bren-runs ~/.cursor/skills/bren-authoring
curl -sS https://raw.githubusercontent.com/brenlabs/bren-skills/main/skills/bren-runs/SKILL.md \
  -o ~/.cursor/skills/bren-runs/SKILL.md
curl -sS https://raw.githubusercontent.com/brenlabs/bren-skills/main/skills/bren-authoring/SKILL.md \
  -o ~/.cursor/skills/bren-authoring/SKILL.md
```

## Install (per-workspace)

Drop the same files in `.cursor/skills/` at the root of your project
instead. Commit if you want them shared with the team.

## Set credentials

```bash
export BREN_API_TOKEN="brn_live_..."
export BREN_ORG="org_..."
```

Cursor's terminal inherits your shell env, so this is all you need.

## Verify

In Cursor's chat, ask:

> List recent brenlabs runs.

The agent should pull up the `bren-runs` skill and curl the API.

## Caveats

- Cursor doesn't have slash-command equivalents to Claude Code's
  `/bren-run`. Drive flows through plain prompts referencing the skill.
- Cursor's skill discovery is less aggressive than Claude Code's — name
  the skill explicitly in your prompt when it doesn't fire on its own.
