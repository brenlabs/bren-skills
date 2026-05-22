# bren-skills

Skills and slash commands for driving [brenlabs](https://bren.run) from
any AI coding agent — Claude Code, Codex, Cursor, anything that consumes
SKILL.md.

## What's in here

```
skills/                      ← portable across tools
  bren-runs/SKILL.md         ← start runs, poll, stream, fetch verdicts
  bren-authoring/SKILL.md    ← CRUD agents, scenarios, skills, plugins, secrets

.claude-plugin/              ← Claude Code only
  marketplace.json           ← lets you `claude plugin install` this repo
  plugin.json
  commands/
    bren-run.md              ← /bren-run <product> <agent> <scenario>
    bren-status.md           ← /bren-status <run_id>
    bren-recent.md           ← /bren-recent
    bren-verdict.md          ← /bren-verdict <run_id>

install/                     ← per-tool install paths
  claude-code.md
  codex.md
  cursor.md
```

## Quick install

| Tool | Command |
|---|---|
| Claude Code | `claude plugin install https://github.com/brenlabs/bren-skills` |
| Codex | See [install/codex.md](install/codex.md) — drop SKILL.md into `~/.codex/skills/` |
| Cursor | See [install/cursor.md](install/cursor.md) — drop SKILL.md into `~/.cursor/skills/` |

After install, set:

```bash
export BREN_API_TOKEN="brn_live_..."   # dashboard → Settings → API tokens
export BREN_ORG="org_..."              # visible in dashboard URL
```

## What the model can do once installed

- *"Start a run with the linear-cli agent against the fetch-backlog scenario."*
- *"What's the status of run_a8b3c2d1?"*
- *"Show me my last 10 runs, failed ones first."*
- *"Fetch the verdict for run_a8b3c2d1 and tell me what went wrong."*
- *"Create a new scenario named 'json-output' that asks the agent to print a JSON object."*
- *"Refresh the cekura-skills plugin to pick up upstream changes."*

The skills cover the run lifecycle and the entity CRUD surface. The
commands (Claude Code only) wrap the most common flows behind one-line
slash invocations.

## Pair with bren-mcp for typed tools

If you want the model to drive brenlabs through structured tool calls
(instead of constructing curl commands in `Bash`), also register the
`bren-mcp` server:

```bash
claude mcp add --scope user --transport http bren https://api.bren.run/mcp \
  --header "Authorization: Bearer $BREN_API_TOKEN" \
  --header "X-Org-Id: $BREN_ORG"
```

This is independent of the plugin install — see
[install/claude-code.md](install/claude-code.md) for why we don't bundle
the MCP declaration in `plugin.json`.

## Compatibility

This repo follows Anthropic's [Claude Code plugin
spec](https://www.claude.com/docs/claude-code/plugins) for the
`.claude-plugin/` layout. Skills use the portable SKILL.md format with
YAML frontmatter (`name`, `description`), so they drop into any agent
that scans for skills in a known directory.

## Updating

Push to `main` and the upstream is the new canonical version.

- Claude Code: `claude plugin update bren`
- Codex / Cursor: re-run the install snippet to fetch the new SKILL.md
- Via brenlabs API: `POST /v1/plugins/{plugin_id}/versions` with
  `{"git_ref": "main"}` — idempotent on unchanged commit SHA

## Related

- [brenlabs docs](https://docs.bren.run) — full product documentation
- [brenlabs/docs](https://github.com/brenlabs/docs) — source for the docs site
- The Mintlify skill — same shape, different domain:
  [mintlify/docs/skill.md](https://github.com/mintlify/docs/blob/main/skill.md)
