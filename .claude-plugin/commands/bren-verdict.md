---
description: Fetch and explain the structured judge verdict for a brenlabs run.
argument-hint: <run_id>
allowed-tools: Bash
---

The user typed: `/bren-verdict $ARGUMENTS`

## Steps

1. Parse `$ARGUMENTS` as a single `run_xxxxxxxx`. Validate the prefix; if
   it's wrong, ask for the right id and stop.

2. `GET /v1/runs/{run_id}` with `BREN_API_TOKEN` + `BREN_ORG`.

3. If `judge_verdict` is null, tell the user the run hasn't reached
   judge phase (still preparing/running/evaluating, or errored before
   judge). Print `state` and `state_reason` so they know why.

4. Otherwise, render the verdict in this layout:

   ```
   ## Verdict — <pass/fail> (<confidence>)

   <verdict.reason>

   ### Criteria
   - <status icon> <criterion>: <evidence first sentence>
   - ...

   ### Flags (severity-sorted)
   - <severity uppercase> <category>: <description>
   - ...

   ### Tool usage
   <tools_used joined>; <total_calls> calls, <failed_calls> failed

   ### Thinking observations
   - Turn N (<type>): <observation>
   - ...
   ```

   Status icons: `met` → ✔, `partial` → ⚠, `missed` → ✘ (these are
   acceptable here — the user is reading a verdict, not editing docs).

5. End with the deep-link to the run page: `https://bren.run/runs/{run_id}`.

Use the `bren-runs` skill for the verdict shape. Don't poll. One read,
one render.
