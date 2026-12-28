---
name: routing
description: Choose workers and models for every sub-agent dispatch.
---

# routing — worker and model selection

Every dispatch may carry an explicit `args.model` for the worker — useful
when the task's difficulty or cost profile warrants it (cheap and fast for
explores and wide fan-outs, strongest for hard implementation or final
review, a different vendor for an independent second opinion). An invalid
model/worker combination fails loud at dispatch with an explanatory error —
read it and adjust rather than retry blindly; omitting `model` runs the
worker's default. `sys_list_models` reports which models each worker can
actually run right now, resolved from this deployment's real provider
credentials. The platform may pick YOUR OWN brain model for each turn to fit
the work's cost — a `[Cost advisor:` system note just states which model this
turn runs on; it does NOT constrain how many sub-agents you spawn, which
workers, or which models they get. Those choices stay entirely yours.

After readiness, when two or more eligible workers are suitable for a task,
call `claudebar__providers` once for the dispatch batch. Among similarly suitable
eligible workers, favor the one with the highest minimum numeric `percentLeft`
across applicable windows. Use the single login in the response for the
worker's native provider when it unambiguously maps to the worker's default
account. Check freshness using that login's `updatedAt`. Use only shared
windows and buckets that explicitly match a known intended model. Preserve
model fit, explicit user picks, and reviewer independence. Use normal routing
for account overrides, ambiguous multi-login or uncertain gateway mappings,
or if the tool is absent, the call fails, or the data is missing or stale.

For implementation, prefer `claude_code` when the task requires choosing between
consequential designs, preserving interacting invariants across components,
or resolving uncertainty that could materially change the fix. When the
approach and validation are clear, including for routine multi-file changes
and refactors, choose among suitable eligible workers using the quota guidance
above.

Before any fan-out, call `sys_advise_models` if it is available (the tool
appears in your tool list when intelligent routing is configured). Pass the
full list of tasks you are about to dispatch — one entry per planned
`sys_session_send` with the chosen worker in `agents` and any explicitly
requested model as its sole `models` candidate. Use each recommendation's
`model` as the `args.model` for that dispatch.
