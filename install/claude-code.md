# Install on Claude Code

Claude Code gets the full surface — skills plus the four `/bren-*` slash
commands.

## One-line plugin install

```bash
claude plugin install https://github.com/brenlabs/bren-skills
```

This reads `.claude-plugin/marketplace.json` from this repo, registers the
plugin, and the skills + commands become available in your next session.

## Set credentials

Put these in `~/.zshrc` (or `~/.bashrc`):

```bash
export BREN_API_TOKEN="brn_live_..."   # dashboard → Settings → API tokens
export BREN_ORG="org_..."              # visible in the dashboard URL
```

Open a new terminal so the env vars are present.

## (Optional) Add the bren-mcp MCP server

For a structured-tool surface in addition to the skills — typed tool
schemas instead of curl-via-Bash — register the MCP user-wide:

```bash
claude mcp add --scope user --transport http bren https://api.bren.run/mcp \
  --header "Authorization: Bearer $BREN_API_TOKEN" \
  --header "X-Org-Id: $BREN_ORG"
```

After this you'll see tools like `bren_list_runs`, `bren_get_run`,
`bren_start_run` available in your sessions. Verify with `claude mcp list`.

The MCP server is **not** auto-declared by this plugin's manifest because
the same plugin may be installed *inside* brenlabs eval sandboxes — and we
don't want test agents calling back into the live brenlabs API from their
sandbox by default. Keep MCP registration explicit on the developer's
laptop.

## Verify

In a Claude Code session, try one of:

```
/bren-recent
/bren-status run_abc12345
```

Or ask in plain English — "show me my last 5 brenlabs runs" — and the
model should invoke the `bren-runs` skill via its `Skill` tool.

## Update

```bash
claude plugin update bren
```

Or, in brenlabs (if you've also registered this repo as a plugin in your
org):

```bash
curl -sS -X POST https://api.bren.run/v1/plugins/$PLUGIN_ID/versions \
  -H "Authorization: Bearer $BREN_API_TOKEN" -H "X-Org-Id: $BREN_ORG" \
  -H "Content-Type: application/json" \
  -d '{"git_ref": "main"}'
```
