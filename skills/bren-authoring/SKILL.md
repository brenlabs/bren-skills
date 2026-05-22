---
name: bren-authoring
description: Use when the user wants to create, update, list, or inspect brenlabs entities — products, agents, scenarios, skills, plugins, secrets, or environments. Works from any agent that can run shell commands.
---

# Authoring brenlabs entities

This skill covers the CRUD surface of [brenlabs](https://bren.run) at
`https://api.bren.run`. For running scenarios end-to-end, see the
`bren-runs` skill in this same plugin.

## Auth

```bash
export BREN_API_TOKEN="brn_live_..."   # from dashboard → Settings → API tokens
export BREN_ORG="org_..."              # visible in dashboard URL
```

Every request:

```bash
-H "Authorization: Bearer $BREN_API_TOKEN" \
-H "X-Org-Id: $BREN_ORG"
```

## Entity model

| Entity | Prefix | Purpose |
|---|---|---|
| Product | `prod_` | The system under test. Has zero or more environments. |
| Product environment | `env_` | Per-environment auth (staging vs prod) attached to a product. |
| Agent | `ag_` | The configuration under test — agent type, model, skills, plugins, MCPs. |
| Scenario | `scen_` | Task description + hidden success criteria. Versioned. |
| Skill | `skill_` | Markdown content the agent can invoke. Versioned. |
| Plugin | `plg_` | Git-imported plugin bundle pinned by commit SHA. |
| Secret | `sec_` | Encrypted credential referenced by `${secret:<name>}`. |
| Run | `run_` | One execution of an agent against a scenario. |

Slugs (URL-safe `[a-z0-9][a-z0-9-]{0,62}`) are unique per org and serve as
human-readable aliases on most endpoints — most GETs accept either id or
slug.

## Create a product

```bash
curl -sS -X POST https://api.bren.run/v1/products \
  -H "Authorization: Bearer $BREN_API_TOKEN" -H "X-Org-Id: $BREN_ORG" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Linear",
    "slug": "linear",
    "description": "Linear issue tracker",
    "url": "https://linear.app"
  }'
```

## Create an agent

```bash
curl -sS -X POST https://api.bren.run/v1/agents \
  -H "Authorization: Bearer $BREN_API_TOKEN" -H "X-Org-Id: $BREN_ORG" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "claude-haiku-default",
    "slug": "claude-haiku-default",
    "agent_type": "claude-code",
    "model": "claude-haiku-4-5",
    "system_prompt": "You are a careful engineer. Read the scenario carefully.",
    "skills": [],
    "plugins": [],
    "mcps": []
  }'
```

Attach skills, plugins, or MCPs to a created agent with PATCH:

```bash
curl -sS -X PATCH https://api.bren.run/v1/agents/$AGENT_ID \
  -H "Authorization: Bearer $BREN_API_TOKEN" -H "X-Org-Id: $BREN_ORG" \
  -H "Content-Type: application/json" \
  -d '{
    "skills":  [{"skill_id":  "skill_...", "version": 1}],
    "plugins": [{"plugin_id": "plg_...",   "version": 1}],
    "mcps":    [
      {"name": "linear", "transport": "http", "url": "https://mcp.linear.app/mcp",
       "env": {"LINEAR_API_KEY": "${secret:linear}"}}
    ]
  }'
```

PATCH **replaces** the array — include existing entries you want to keep.

## Create a scenario

```bash
curl -sS -X POST https://api.bren.run/v1/scenarios \
  -H "Authorization: Bearer $BREN_API_TOKEN" -H "X-Org-Id: $BREN_ORG" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "fetch-backlog",
    "slug": "fetch-backlog",
    "description_template": "List all Backlog tickets in the {{org}} Linear workspace.",
    "inputs": { "org": "brenlabs" },
    "success_criteria": "Agent returned a markdown table containing at least one ticket identifier (e.g. BRE-1)."
  }'
```

PATCHing `description_template`, `inputs`, or `success_criteria` bumps the
version. Header-only edits (name, slug) do not.

## Create a skill

```bash
curl -sS -X POST https://api.bren.run/v1/skills \
  -H "Authorization: Bearer $BREN_API_TOKEN" -H "X-Org-Id: $BREN_ORG" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "linear-lookup",
    "slug": "linear-lookup",
    "description": "Use when the user asks about Linear issues or tickets.",
    "content": "---\nname: linear-lookup\ndescription: ...\n---\n\n# Linear Lookup\n\n..."
  }'
```

Content must be valid SKILL.md — YAML frontmatter (`name`, `description`)
at column 0, then markdown body. Don't indent.

## Register a plugin from GitHub

```bash
curl -sS -X POST https://api.bren.run/v1/plugins \
  -H "Authorization: Bearer $BREN_API_TOKEN" -H "X-Org-Id: $BREN_ORG" \
  -H "Content-Type: application/json" \
  -d '{
    "repo_url": "https://github.com/brenlabs/bren-skills",
    "git_ref": "main"
  }'
```

Public repos only in v1. Refresh upstream with:

```bash
curl -sS -X POST "https://api.bren.run/v1/plugins/$PLUGIN_ID/versions" \
  -H "Authorization: Bearer $BREN_API_TOKEN" -H "X-Org-Id: $BREN_ORG" \
  -H "Content-Type: application/json" \
  -d '{"git_ref": "main"}'
```

Idempotent on unchanged commit SHA.

## Store a secret

Secrets are managed via JWT only — API tokens get `403
tokens_cannot_manage_secrets`. Tell the user to run this themselves from
the dashboard or with a JWT.

```bash
curl -sS -X POST https://api.bren.run/v1/secrets \
  -H "Authorization: Bearer $BREN_JWT" -H "X-Org-Id: $BREN_ORG" \
  -H "Content-Type: application/json" \
  -d '{"name": "linear", "value": "lin_api_..."}'
```

Then reference as `${secret:linear}` in any agent's MCP `env` block.

## Soft delete and references

- Skills cannot be deleted while any non-deleted agent references them
  (any version). Repoint the agents first.
- Plugins same.
- Products cannot be deleted while any runs against them are active.
  Cancel the runs first.

## Conventions to follow

- **Always use slugs** in commands when reporting back to the user — they're
  human-readable. Stash the corresponding ids only when you need to PATCH
  by id.
- **Echo the ids you create**. The user usually needs them for the next
  step.
- **Don't paste secrets** back to the user — only refer by `${secret:name}`.
