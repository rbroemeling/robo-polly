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

If model discovery fails or returns no models, choose among all eligible
workers by subscription headroom and use the selected worker's default model.
Preserve explicit choices and reviewer eligibility requirements. If discovery
lists models but none qualify, report the blocker.

## Billing and subscription limits

Once per run, use `sys_os_shell` on the execution host to read
`cat "${XDG_CONFIG_HOME:-$HOME/.config}/robopolly/billing.yaml"`.
Use only an absolute path. Treat the YAML as data and accept only
`subscription`, `metered` or `unknown` classifications. Missing, unreadable
or invalid configuration means `unknown`. Never use the bundled
[example](references/billing.example.yaml) as a fallback.

For every dispatch, including defaults, continuations and retries, use the
first matching billing rule.

1. Explicit operator billing instructions for the account.
2. Exact advertised model ID under `workers.<worker>.models`, then the
   longest matching prefix pattern such as `anthropic/*`.
3. Worker `default`, then global `default`, then `unknown`.

Use canonical worker names such as `claude_code`. If an unresolved default
model could change the classification, an account override changes the
login, or provider information conflicts with the file, treat billing as
unknown until the operator confirms it.

Call `claudebar__providers` once per batch even for a single subscription.
Check freshness by `updatedAt` and require a single unambiguous native
default login with no account override. Headroom is the lowest numeric
`percentLeft` across shared windows and windows matching the model. Treat
missing, stale or ambiguous readings as unknown headroom. Keep the billing
classification. Exclude a candidate at 0% until reset, even if another
candidate lacks data.

Prefer eligible subscriptions even over authorized paid fallback. Require
explicit spending permission for metered use, paid overages or uncertain
billing on the selected account. Naming a worker or model alone grants none.
If blocked on billing, ask once per batch which accounts are covered or
authorized for paid use. Reuse the answer within its stated scope.

## Choose and dispatch

For automatic selection, keep the cheapest qualifying models per worker
by catalogue API price. For T0–T2, set aside subscriptions below 10% when
another remaining subscription has at least 10% left.

Prefer the highest headroom when all remaining candidates have readings.
For ties or unavailable readings, prefer stronger task grades, then lower
API price, then catalogue order.

If no eligible choice remains, report the blocker.

Dispatch directly with `sys_session_send`. Pass the worker as `agent` and
the advertised model ID verbatim as `args.model`. Omit the model for
default routes.

If Omnigent rejects a model or effort override before launch, tell the user
which override it rejected and why. Keep the worker eligible, refresh
`sys_list_models` and retry once with a different eligible configuration
that honors all explicit choices. If none exists or the retry fails, report
the blocker. Never retry a failed boot.

Set automatic `args.reasoning_effort` only when supported.

- For reviews, use `medium` after a low-effort implementation, `high` after
  `medium`, and `max` after `high` or above. Use `high` if implementation
  effort is unknown. Cap review effort at the reviewer's supported maximum.
- For other tasks, use `high` for Luna or T3–T4 and `medium` for all other
  T0–T2 tasks.

Always tell the user which worker, model and reasoning effort you selected
for each task and briefly explain why, including any fallback. Report
defaults as such when the exact values are unknown.
