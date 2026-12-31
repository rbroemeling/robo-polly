---
name: routing
description: Choose a worker, model and reasoning effort for each delegated task.
---

# Routing delegated work

Continue an existing session by its original worker and title or by session ID.
Omit both `args.model` and `args.reasoning_effort` on continuations, including
fixes sent back to an implementer. Both overrides apply only at creation.

## Build candidates for new sessions

After roster preflight, read [the catalogue](references/model-capabilities.md)
with `read_skill_file(skill_name="routing", path="references/model-capabilities.md")`.
Reuse it for the run. Call `sys_list_models` once per new dispatch batch,
including a single task. Pair each ready worker with its own advertised IDs.
Exclude workers reporting `source: "none"` even if their CLI is installed.

- Automatically consider catalogue GPT models on `codex` and Claude models
  on `claude_code`. Match exact versions and use the worker's verbatim ID.
  Exclude gateway routes and aliases whose exact version is unknown.
- Honor explicit worker, model and effort requests, including other available
  workers or models. Constrain only the requested dimensions. If the user
  picks `opencode` or `agy` without a model, omit the model. Report incompatible
  or unavailable requests instead of silently substituting.

## Size each task independently

Use the catalogue's T0–T4 requirements and any additional tool, design and
long-horizon needs. Reserve T0 for checkable extraction from supplied material.
Tracing a failure through a repository needs at least T1. Start routine reviews
at T2. Require both Software S and Architecture S for critical changes.

For every review, require a different model vendor and a catalogue Software
grade at least as high as both the implementer's grade and the review task's
minimum (S > A > B > C). Apply these requirements before ranking, even for
explicit requests and repeat reviews. Exclude candidates with unknown grades
or vendors. If the implementer's grade or vendor is unknown or no reviewer
qualifies, block sign-off and ask the operator.

For each eligible worker keep the lowest API price group meeting the task's
requirements. Use price as a rough efficiency signal within a worker only.
Prefer stronger relevant grades at the same price. For example, a localized
fix can use Terra or Sonnet. Choosing interfaces needs at least Sol or Sonnet.
Never lower a requirement to fill a slot. Explicit model choices override
sizing only outside review. Readiness always applies.

If discovery fails or returns no IDs across eligible workers, an unpinned
T0–T1 task may use an eligible native worker of known vendor without model
or effort overrides. Disclose the unverified choice. Stop and report any
unverifiable explicit model or lack of a suitable route.

## Choose among qualified pairs

When two or more workers qualify, call `claudebar__providers` once for the
batch. For consequential implementation decisions or interacting invariants,
prefer a qualified `claude_code` pair. Otherwise prefer the highest
minimum numeric `percentLeft` across applicable windows. Use only a single
login unambiguously mapped to the worker's native default account, fresh
by `updatedAt`, and shared windows or buckets matching the candidate model.
Skip quota ranking for account overrides, ambiguous mappings, stale or missing
data, or tool failure. Retain only the preferred pairs, including ties.

When `sys_advise_models` is available, batch the remaining choices in one
`tasks` list. For each new session with known candidates, pass its unique
`title`, full `args.input` as `task`, and an `agents` entry per eligible
worker with its nonempty `models` list. A requested model is the sole option.
Never send an empty list, which can reopen the worker's full catalogue.

Match advice by title. Accept only a surviving (agent, model) pair for that
task. On missing, ambiguous, failed or out-of-set advice, use the first
surviving pair in catalogue order, preserving any explicit constraints.
Pass the chosen worker as `agent` and model ID as `args.model` to
`sys_session_send`. If rejected, inspect the error and
refresh discovery before choosing again. Never retry a failed boot.

When supported, set `args.reasoning_effort` to high for Luna, reviews or
T3–T4, low for other T0 tasks, and medium for remaining T1–T2 tasks.
Respect explicit effort. Omit automatic effort when support is uncertain.
The catalogue's benchmark effort is descriptive. A cost note about the
orchestrator does not constrain worker selection.
