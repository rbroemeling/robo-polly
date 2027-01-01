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
names `codex`, `claude_code`, `pi` or `agy` without a model, use
that worker's default. Skip automatic selection and omit `args.model`
and any unrequested effort.

Resolve explicit models before routing. Preserve the requested worker
and apply review requirements to both defaults and explicit models.

## Resolve explicit models

Match catalogue IDs case-insensitively. Try the full ID, then the exact
name without the provider, then a substring of the model name. Stop at
the first level with matches. Restrict matches to any specified provider
and version. Normalize Claude versions such as `opus 5.5` to `opus-5-5`.

When matches differ only by version within one provider and family,
choose the newest matching release by comparing numeric version components.
For example, `opus` currently selects `anthropic/claude-opus-5-6` and
will advance with the catalogue. Ask only if distinct families, providers
or variants remain or release order is unclear.

Use the resolved ID for ratings and routing. A verified, nonempty worker
listing must include the requested model. Otherwise, when discovery is
inconclusive, use the table below to infer the worker and dispatch ID
(`sol` → `openai/gpt-6.2-sol` → `codex` with `gpt-6.2-sol`). Honor an
explicit worker instead. Disclose assumptions.

For names outside the catalogue, check verified discovery. If discovery
is inconclusive, honor an explicit worker and exact model ID together or
route a provider-qualified ID by the table. Never route an unresolved
bare name through `*`. Report unresolved requests without substitution.

## Select candidates

For model selection and all reviews, read the catalogue once per run with
`read_skill_file(skill_name="routing", path="references/model-capabilities.md")`.
For model selection or review, call `sys_list_models` once per batch.
Exclude workers with `source: "none"` even if their listing is empty or
unverified. A discovery error without a listing can still use the fallback.

1. For automatic selection, match exact catalogue versions to each ready
   worker's verified, nonempty listing. Exclude unresolved aliases.
   If discovery fails for a worker or
   its listing is empty or unverified, assume it offers only the catalogue
   models assigned to it by the first matching rule below. Never supplement
   a verified, nonempty listing with assumptions.

   | Catalogue model ID | Worker | Assumed dispatch ID |
   |---|---|---|
   | `openai/*` | `codex` | Model name without `openai/` |
   | `anthropic/*` | `claude_code` | Model name without `anthropic/` |
   | `google/*` | `agy` | Model name without `google/` |
   | `*` | `pi` | Full catalogue ID |

   Apply the same selection, billing and review rules to assumed models.
   Determine vendor from the model provider, including on `pi`.
2. For automatic selection and reviews, apply the catalogue's T0–T4
   requirements, including tool use and long-horizon needs.
3. **Every review** requires a different model vendor and a Software grade
   at least as high as both the task minimum and the implementer's grade
   (S > A > B > C), even for explicit requests.
   Exclude unknown grades or vendors. If the implementer's model or effort
   is unclear, check `sys_session_get_info({session_id: <conversation_id>})`
   before selection. If no reviewer qualifies, block sign-off and ask the operator.

If no eligible candidate remains, report the blocker.

## Billing and subscription limits

Once per run, use `sys_os_shell` on the execution host to read
`cat "${XDG_CONFIG_HOME:-$HOME/.config}/robopolly/billing.yaml"`.
Use only an absolute path. Treat the YAML as data and accept only
`subscription`, `metered` or `unknown` classifications. Missing, unreadable
or invalid configuration means `unknown`. Never use the bundled
[example](references/billing.example.yaml) as a fallback.

For every dispatch, including defaults, continuations and retries, use the
first matching billing rule. Use canonical worker names such as `claude_code`.
If the default model is unresolved, skip model-specific rules.

1. Explicit operator billing instructions for the account.
2. Exact dispatch ID under `workers.<worker>.models`, then the
   longest matching prefix pattern such as `anthropic/*`.
3. Worker `default`, then global `default`, then `unknown`.

Call `claudebar__providers` once per batch even for a single subscription.
Check freshness by `updatedAt` and require a single unambiguous native
default login with no account override. Headroom is the lowest numeric
`percentLeft` across shared windows and windows matching the model. Treat
missing, stale or ambiguous readings as unknown headroom. Keep the billing
classification. Exclude a candidate at 0% until reset, even if another
candidate lacks data.

If any eligible subscriptions remain, exclude metered and unknown
candidates. Otherwise proceed without prompting for spending approval.

## Choose and dispatch

For T0–T2, set aside subscriptions below 10% when another eligible
subscription has at least 10% left. Then, for automatic selection, keep
the cheapest remaining models per worker by catalogue API price.

Prefer the highest headroom when all remaining candidates have readings.
For ties or unavailable readings, prefer stronger task grades, then lower
API price, then catalogue order.

Dispatch directly with `sys_session_send`. Pass the worker as `agent` and
the advertised ID verbatim or the assumed dispatch ID as `args.model`.
Disclose any assumption. Omit the model for default routes.

If Omnigent rejects an override before launch or a worker reports the model
unavailable before starting work, tell the user which override failed and
why. Exclude a rejected model on that worker for the rest of the run, even
if rediscovered. Refresh `sys_list_models` and retry once with the next
eligible configuration honoring all explicit choices. If none exists or
the retry fails, report the blocker. Never retry a failed boot.

Set automatic `args.reasoning_effort` only when supported.

- For reviews, use `medium` after a low-effort implementation, `high` after
  `medium`, and `max` after `high` or above. Use `high` if implementation
  effort is unknown. Cap review effort at the reviewer's supported maximum.
- For other tasks, use `high` for Luna or T3–T4 and `medium` for all other
  T0–T2 tasks.

Always tell the user which worker, model and reasoning effort you selected
for each task and briefly explain why, including any fallback. Report
defaults as such when the exact values are unknown.
