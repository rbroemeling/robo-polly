---
name: routing
description: Choose a worker, model and reasoning effort for each delegated task.
---

# Routing delegated work

For continuations, reuse the session ID or original worker and title. Omit
`args.model` and `args.reasoning_effort`. Recheck reviewer eligibility before
reusing a review session.

## Select candidates

Read the catalogue once per run with
`read_skill_file(skill_name="routing", path="references/model-capabilities.md")`.
Call `sys_list_models` once per batch of new sessions, including single tasks.
Use only ready workers and exclude listings with `source: "none"`.

1. Honor explicit worker, model and effort choices. Report incompatible or
   unavailable choices instead of substituting.
2. For automatic selection, match catalogue versions to advertised IDs on
   `codex` (GPT) and `claude_code` (Claude). Exclude gateways and unresolved
   aliases. If the user requests `opencode` or `agy` without a model, use
   its default outside review.
3. Classify each task independently using the catalogue's T0–T4 requirements,
   including tool use and long-horizon needs. An explicit model overrides
   capability requirements only outside review.
4. **Every review** requires a different model vendor and a Software grade
   at least as high as both the task minimum and the implementer's grade
   (S > A > B > C), even for explicit requests.
   Exclude unknown grades or vendors. If the implementer's model is unclear,
   check its `sys_session_get_info({session_id: <conversation_id>})` before
   selection. If no reviewer qualifies, block sign-off and ask the operator.
5. Unless the model was specified, keep each worker's cheapest qualifying
   models by catalogue API price. Prefer stronger relevant grades at equal
   price. API prices do not measure subscription usage.

If discovery fails or returns no IDs, an unpinned T0–T1 task outside review
may use an eligible `codex` or `claude_code` worker without overrides.
Disclose this fallback. Otherwise stop and report any lack of candidates.

## Choose and dispatch

For consequential implementation decisions or interacting invariants, prefer
a qualified `claude_code` worker. For equally suitable workers, call
`claudebar__providers` once per batch. Prefer the highest minimum numeric
`percentLeft` across shared and matching model windows. Compare only fresh
`updatedAt` data from a single unambiguous native default login per worker.
Skip quota ranking on account overrides, missing or stale data, or tool failure.

Dispatch a sole choice directly. For unresolved choices, call `sys_advise_models`
once per batch if available. Each entry in `tasks` needs a unique `title`,
the full `args.input` as `task`, and one `agents` entry per remaining worker
with its `agent` and nonempty `models` list. Empty lists reopen discovery.

Accept only a unique recommendation matching the task title and an eligible
worker/model pair. Without valid advice, use the first remaining pair in
catalogue order. Pass `agent` and the advertised model ID verbatim as
`args.model` to `sys_session_send`. Omit the model for default routes.

Unless the user specifies `args.reasoning_effort`, use `high` for Luna,
reviews and T3–T4, `low` for other T0 tasks and `medium` otherwise.
Omit automatic effort when support is uncertain.
