---
name: bren-runs
description: Use when the user wants to start a brenlabs run, check the status of a running scenario, fetch a judge verdict, or stream live run output. Tools-agnostic — works from any agent that can execute shell commands.
---

# brenlabs runs

You can drive [brenlabs](https://bren.run) from this session using its REST
API at `https://api.bren.run`. This skill teaches you the run lifecycle and
the exact endpoints to hit.

## Auth

The user authenticates with two environment variables that they set in
their shell **before** launching this session:

- `BREN_API_TOKEN` — a long-lived API token starting with `brn_live_`,
  generated in the brenlabs dashboard under **Settings → API tokens**.
- `BREN_ORG` — the org id, prefixed `org_`, visible in the dashboard URL.

Every request needs both:

```bash
-H "Authorization: Bearer $BREN_API_TOKEN" \
-H "X-Org-Id: $BREN_ORG"
```

If either env var is unset, stop and tell the user to set them. Don't ask
them for the value to type back — they should `export` it themselves so it
doesn't leak into the conversation transcript.

## Run lifecycle

A run progresses through these states:

```
queued → preparing → running → evaluating → succeeded | failed | errored | timed_out | cancelled
```

While `preparing`, the row also carries a `preparing_phase`:
`resolving → pulling → materializing`. `running` and `evaluating` have no
substates.

Terminal states are immutable.

## Start a run

```bash
curl -sS -X POST https://api.bren.run/v1/runs \
  -H "Authorization: Bearer $BREN_API_TOKEN" \
  -H "X-Org-Id: $BREN_ORG" \
  -H "Content-Type: application/json" \
  -d '{
    "product_id":  "prod_...",
    "agent_id":    "ag_...",
    "scenario_id": "scen_..."
  }' | jq '.id'
```

If the user gives you slugs rather than ids, look them up first:

```bash
curl -sS "https://api.bren.run/v1/agents/<slug>" \
  -H "Authorization: Bearer $BREN_API_TOKEN" -H "X-Org-Id: $BREN_ORG"
```

## Poll for terminal state

```bash
curl -sS "https://api.bren.run/v1/runs/$RUN_ID" \
  -H "Authorization: Bearer $BREN_API_TOKEN" -H "X-Org-Id: $BREN_ORG" \
  | jq '{state, preparing_phase, judge_passed, judge_confidence, state_reason}'
```

Backoff: wait 2s between polls for the first 30s, then 5s. Don't hammer.

## Stream the live event channel

```bash
curl -N "https://api.bren.run/v1/runs/$RUN_ID/stream" \
  -H "Authorization: Bearer $BREN_API_TOKEN" -H "X-Org-Id: $BREN_ORG"
```

Server-Sent Events. Each line beginning with `data: ` is one event:
`agent.start`, `tool.*`, `agent.think`, `judge.verdict`, `run.done`,
`error.run`. If the run is already terminal, the endpoint replays the
event log from object storage and closes.

## Fetch the structured verdict

```bash
curl -sS "https://api.bren.run/v1/runs/$RUN_ID" \
  -H "Authorization: Bearer $BREN_API_TOKEN" -H "X-Org-Id: $BREN_ORG" \
  | jq '.judge_verdict'
```

The verdict shape:

```json
{
  "passed": bool,
  "confidence": 0.0..1.0,
  "reason": "one-sentence summary",
  "criteria_analysis": [
    {"criterion": "...", "status": "met|partial|missed", "evidence": "..."}
  ],
  "flags": [
    {"severity": "critical|warning|info", "category": "...", "description": "..."}
  ],
  "tool_usage": {"tools_used": [...], "total_calls": N, "failed_calls": N},
  "thinking_observations": [
    {"turn": N, "type": "wrong_assumption|...", "observation": "..."}
  ]
}
```

## List recent runs

```bash
curl -sS "https://api.bren.run/v1/runs?limit=10" \
  -H "Authorization: Bearer $BREN_API_TOKEN" -H "X-Org-Id: $BREN_ORG" \
  | jq '.items[] | {id, state, judge_passed, scenario_id, agent_id, created_at}'
```

## Cancel a run

```bash
curl -sS -X POST "https://api.bren.run/v1/runs/$RUN_ID/cancel" \
  -H "Authorization: Bearer $BREN_API_TOKEN" -H "X-Org-Id: $BREN_ORG"
```

Only works while non-terminal. Idempotent on already-cancelled runs.

## Error patterns

| Symptom | Likely cause |
|---|---|
| `401 unauthorized` | `BREN_API_TOKEN` wrong, revoked, or missing. |
| `403 forbidden` | Token is org-scoped to a different org than `BREN_ORG`. |
| `404 run_not_found` | Wrong run id, or run belongs to a different org. |
| `409 product_has_active_runs` (on delete) | Cancel the runs first. |
| Run stuck in `preparing/pulling` for > 60s | Image fetch issue; check the run's `state_reason` after it errors. |
