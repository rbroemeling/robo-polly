---
name: routing
description: Choose a worker, model and reasoning effort for each delegated task.
---

# Routing delegated work

For continuations, reuse the session ID or original worker and title. Omit
`args.model` and `args.reasoning_effort`. Recheck reviewer eligibility before
reusing a review session.

## User overrides

Use only ready workers. Honor the user's worker, model and effort choices.
Report unavailable or incompatible choices without substitution.

Treat `claude` as shorthand for the `claude_code` worker. If the user
names `codex`, `claude_code`, `opencode` or `agy` without a model, use
that worker's default. Skip automatic selection and omit `args.model`
and any unrequested effort.

If they specify a model, consider only workers offering it. Apply review
requirements to both defaults and explicit models before dispatch.

## Select candidates

For automatic selection and all reviews, read the catalogue once per run with
`read_skill_file(skill_name="routing", path="references/model-capabilities.md")`.
For model selection or review, call `sys_list_models` once per batch.
Exclude listings with `source: "none"`.

1. For automatic selection, match catalogue versions to advertised IDs on
   `codex` (GPT) and `claude_code` (Claude). Exclude gateways and unresolved
   aliases.
2. For automatic selection and reviews, apply the catalogue's T0–T4
   requirements, including tool use and long-horizon needs.
3. **Every review** requires a different model vendor and a Software grade
   at least as high as both the task minimum and the implementer's grade
   (S > A > B > C), even for explicit requests.
   Exclude unknown grades or vendors. If the implementer's model or effort
   is unclear, check `sys_session_get_info({session_id: <conversation_id>})`
   before selection. If no reviewer qualifies, block sign-off and ask the operator.
4. For automatic selection, keep all models tied for the lowest qualifying
   API price on each worker. API prices do not measure subscription usage.

If discovery fails or returns no IDs across eligible workers, choose among
eligible `codex` and `claude_code` defaults by subscription headroom. Use only
shared windows for unknown defaults and break unresolved ties alphabetically
by worker name. Preserve explicit choices and review requirements. If no
worker remains or discovery lists models but none qualify, report the blocker.

## Choose and dispatch

If multiple candidates remain, call `claudebar__providers` once per batch.
Compare only when every candidate has fresh data (check `updatedAt`) from
a single unambiguous native default login with no account override.
Skip the comparison if any candidate lacks a reading.

For each candidate, define headroom as the lowest numeric `percentLeft`
across shared windows and windows matching its model. Prefer the candidate
with the highest headroom.

If headroom is tied or unavailable, prefer stronger catalogue grades for
the task, then lower API price, then the first model in catalogue order.

Dispatch directly with `sys_session_send`. Pass the worker as `agent` and
the advertised model ID verbatim as `args.model`. Omit the model for
default routes.

If Omnigent rejects a model or effort override before launch, keep the
worker eligible. Refresh `sys_list_models` and retry once with a different
eligible configuration that honors all explicit choices. If none exists
or the retry fails, report the blocker. Never retry a failed boot.

Set automatic `args.reasoning_effort` only when supported.

- For reviews, use `medium` after a low-effort implementation, `high` after
  `medium`, and `max` after `high` or above. Use `high` if implementation
  effort is unknown. Cap review effort at the reviewer's supported maximum.
- For other tasks, use `high` for Luna or T3–T4 and `medium` for all other
  T0–T2 tasks.

Always tell the user which worker, model and reasoning effort you selected
for each task and briefly explain why, including any fallback. Report
defaults as such when the exact values are unknown.
