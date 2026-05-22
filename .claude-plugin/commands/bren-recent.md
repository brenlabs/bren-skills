---
description: List the last 10 brenlabs runs in the current org with their states and verdicts.
argument-hint: (no arguments)
allowed-tools: Bash
---

The user typed: `/bren-recent $ARGUMENTS`

## Steps

1. Ignore `$ARGUMENTS` — this command takes no positional args.

2. `GET /v1/runs?limit=10` with `BREN_API_TOKEN` + `BREN_ORG`. If the
   user *did* pass an argument, treat it as a `limit` hint (e.g.
   `?limit=25`) — clamp to 100.

3. Print a compact markdown table with these columns:

   | run_id | state | judge | confidence | scenario | agent | created |

   - `run_id`: prefix only (`run_abc12345`)
   - `state`: as-is (succeeded/failed/errored/etc.)
   - `judge`: `pass` / `fail` / `—` (when no verdict)
   - `confidence`: 2-decimal or `—`
   - `scenario`, `agent`: their slugs (look up if the run row only has ids)
   - `created`: relative time ("2m ago", "1h ago", "3d ago")

4. Below the table, summarise: total pass / fail / errored counts.

Use the `bren-runs` skill for endpoint details. Don't paginate further
unless the user asks for more.
