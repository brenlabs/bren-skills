---
description: Start a brenlabs run for an agent + scenario, then stream the live event channel until terminal.
argument-hint: <product_slug_or_id> <agent_slug_or_id> <scenario_slug_or_id>
allowed-tools: Bash
---

The user typed: `/bren-run $ARGUMENTS`

Run a brenlabs scenario end-to-end.

## Steps

1. Parse `$ARGUMENTS` as three whitespace-separated tokens: a product, an
   agent, and a scenario. Each is either a slug or an id. If fewer than
   three tokens, ask the user clarifying questions and stop.

2. Resolve each slug to an id. Use the corresponding GET endpoint
   (`/v1/products/{slug}`, `/v1/agents/{slug}`, `/v1/scenarios/{slug}`)
   with `BREN_API_TOKEN` + `BREN_ORG` headers. If the token or org is
   unset, tell the user and stop.

3. POST `/v1/runs` with the three ids. Capture the returned `run_id`.

4. Stream `/v1/runs/{run_id}/stream` until you see a `run.done`,
   `error.run`, or `judge.verdict` event. For each event, print one
   compact line — type + arg field.

5. Once terminal, fetch the full run row with `GET /v1/runs/{run_id}`
   and report:
   - `state`, `state_reason` if non-null
   - `judge_passed`, `judge_confidence`
   - The verdict's `reason` line
   - A link the user can open: `https://bren.run/runs/{run_id}`

Use the `bren-runs` skill for the exact endpoint shapes and auth pattern.

Do not paste API tokens or secrets back to the user.
