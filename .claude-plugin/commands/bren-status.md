---
description: Show the current state of a brenlabs run in one line.
argument-hint: <run_id>
allowed-tools: Bash
---

The user typed: `/bren-status $ARGUMENTS`

## Steps

1. Parse `$ARGUMENTS` as a single `run_xxxxxxxx` id. If it doesn't match
   `^run_[a-z0-9]{8}$`, ask the user for the right id and stop.

2. `GET /v1/runs/{run_id}` with `BREN_API_TOKEN` + `BREN_ORG`.

3. Print one compact summary line:

   ```
   <run_id>  state=<state>  phase=<preparing_phase or "->" if null>  judge=<pass/fail/?>  conf=<confidence or "—">  dur=<seconds>
   ```

4. If `state_reason` is non-null, print it on a second line.

5. If `state` is non-terminal, mention that the user can stream live with
   `/bren-run` or `curl -N /v1/runs/{run_id}/stream`.

Use the `bren-runs` skill for state semantics. Don't poll — just one read.
