# Model capabilities for delegated work

The OpenAI and Anthropic ratings are from 2026-12-31. The two DeepInfra
entries use Prime Radiant ratings generated at 2027-01-01T06:33:38Z and
provider data fetched at 2027-01-01T17:45:56Z. The task requirements below
are RoboPolly's initial estimates.

## Model ratings

| Model ID | API $/1M | Effort | Overall | Software | Architecture | Tools | Long horizon | Orchestration |
|---|---:|---|---|---|---|---|---|---|
| `deepseek-ai/DeepSeek-V4.1-Flash-1214` | $0.147 | max | A (146) | A | A | — | A* | A* |
| `claude-haiku-5-5` | $0.20 | high | C (139) | B | C | C* | B* | C* |
| `gpt-6-luna` | $0.20 | max | C (137) | C | C | C* | C* | C* |
| `gpt-6.1-terra` | $2 | max | A (146) | A | B | A* | A* | A |
| `moonshotai/Kimi-K3.1-Pro` | $3.80 | max | A (147) | A | A | B* | B* | B |
| `gpt-6.2-sol` | $4 | max | A (148) | A | A | B* | A* | A |
| `claude-sonnet-5-6` | $4 | medium | S (153) | A | A | S* | A* | S* |
| `claude-opus-5-5` | $8 | high | A (151) | S | S | A* | B* | B |
| `claude-opus-5-6` | $8 | medium | S (157) | S | S | S* | S* | S* |
| `claude-fable-5-2` | $16 | max | S (155) | S | S | S* | S* | S* |
| `gpt-6.3-astra` | $16 | max | S (159) | S | S | S* | S* | S* |

Prime Radiant grades each capability independently from S (highest) through
A, B and C. An asterisk marks provisional evidence. A dash means no published
grade. The overall index in parentheses is relative to the active cohort and
can shift between snapshots.
Effort records the setting used for grading. Results at other settings
may differ.

API prices are USD per million tokens, blended as `(3 × input + output) / 4`.
DeepInfra is metered. Its [model index](https://api.deepinfra.com/v1/models)
supplies the full DeepSeek and Kimi IDs and [prices](https://deepinfra.com/pricing).
Kimi's $3.80 includes a 5% discount on the regular $4 blended rate.
Subscription allowances, model-specific limits and the account's billing
method are separate from these prices.

## Task requirements

A dispatch purpose describes the worker's job. Difficulty depends on the
judgment required, the consequences of an error and how easily the result
can be checked. A one-line authorization fix can carry more risk than a
mechanical rename across dozens of files.

| Tier | Example | Suggested minimum capability |
|---|---|---|
| T0 Mechanical | Extract failed test names from a supplied log | Directly checkable output with no independent investigation |
| T1 Routine | Reproduce a localized bug or add a regression test following an existing pattern | Software A |
| T2 Standard | Implement a feature across components with well-defined interfaces | Software A, architecture A when choosing interfaces |
| T3 Complex | Diagnose a race or redesign a subsystem with interacting invariants | Software S for debugging, architecture S for design |
| T4 Critical | Change access controls or review a migration that could lose data | Software S and architecture S, with independent verification |

Additional requirements depend on the work involved.

- **Bulk extraction.** GPT-6 Luna and Claude Haiku 5.5 both score A* for
  bulk work and triage (`fast_grunt`), making them candidates for T0.
- **Search and exploration.** Extracting supplied facts can be T0. Tracing
  behaviour across a repository requires engineering judgment. Stateful
  tool sequences also call for Tools A or better.
- **Implementation.** Sustained autonomous work calls for Long horizon A
  or better. A large context window alone says little about whether a
  worker can maintain progress over many turns.
- **Review.** Estimate the difficulty of finding a defect in the change.
  Use T2 as a starting point for routine reviews and T4 for critical ones.
  Reviewer independence remains a separate requirement.

Prime Radiant lists code review, terminal operations and long context as
uncalibrated. The review estimates use software and architecture as proxies.
Provisional grades alone provide weak evidence for high-risk work.

## Matching models to workers

OpenAI and Anthropic IDs omit their Prime Radiant vendor prefixes.
A catalogue entry establishes neither availability nor billing.
Check the target worker's `sys_list_models` result for a dispatchable ID.
Only associate an alias with a rating when its exact version is known.
For example, an `opus` alias resolving to 5.5 cannot inherit the 5.6 ratings.

## Refreshing the snapshot

1. Check the date, pricing assumptions and coverage gaps in the
   [routing guide](https://primeradiant.com/model-capabilities/capabilities.md).
2. Check grades, effort and provisional markers in the full
   [capabilities dataset](https://primeradiant.com/model-capabilities/capabilities.json).
   Verify rounded scores and OpenAI and Anthropic prices against the
   [global frontier](https://primeradiant.com/model-capabilities/frontier.json).
   The compact guide omits some models.
3. Compare model IDs with Omnigent discovery for `codex`, `claude_code` and `pi`.
   Keep account-specific availability and aliases out of the snapshot.
4. Update the date and attribution alongside the ratings. Review changes
   to RoboPolly's task requirements separately from benchmark updates.

Adapted from [Model Capabilities by Prime Radiant](https://primeradiant.com/model-capabilities/),
licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
RoboPolly selected models and capability columns, shortened identifiers,
added DeepInfra IDs and prices, sorted by price and added task requirements.
