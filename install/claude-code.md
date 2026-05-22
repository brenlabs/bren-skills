# Install on Claude Code

Claude Code gets the full surface — skills plus the four `/bren-*` slash
commands.

## One-line install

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
