# Model routing

This file routes each subagent role in this repo to a subagent, and names the model and reasoning effort that subagent runs on.

`implement-spec` reads it for its exploration, implementer, merger and fix subagents, and for each ticket's tier. The other roles apply whenever any session dispatches that kind of subagent. Dispatch the role's subagent, and pass its `model` and `effort` on every dispatch.

Each line reads `role: subagent, model @effort`.

- The subagent is one of the plugin's agents: `explorer` reads, `implementer` changes the repo, `fast-worker` does trivial tickets and trivial jobs, and `advisor` judges.
- The model is an alias (`haiku`, `sonnet`, `opus`, `fable`). The effort is optional; its levels are `low`, `medium`, `high`, `xhigh` and `max`.
- `inherit` in place of the model runs the subagent on the dispatching session's model.
- A comma-separated list of models is a panel: one subagent per model.

Every subagent a skill dispatches is one of these four. Never dispatch a general-purpose subagent.

If the harness can't choose a subagent's model, dispatch the subagent and ignore the model.

## Fixed roles

- exploration: explorer, sonnet @medium
- research: explorer, sonnet @medium
- research, novel or contested: explorer, opus @high
- wayfinder research: explorer, sonnet @medium
- architecture walker: explorer, opus @high
- code-review standards reviewer: explorer, sonnet @medium
- code-review spec reviewer: explorer, opus @high
- brainstorm designers: explorer, opus, fable, sonnet
- brainstorm critics: explorer, opus @medium
- cold reader: explorer, sonnet @medium
- merger: implementer, opus @low
- merger with conflicts: implementer, opus @medium
- review fix implementer: implementer, opus @high
- advisor: advisor, fable @medium

## Tickets, by tier

A ticket goes to the subagent of its tier:

- trivial: fast-worker, sonnet @high
- standard: implementer, opus @medium
- hard: implementer, opus @high
- judgment: advisor, fable @medium

Pick the tier from what the ticket is:

- **trivial**: the change is fully stated and mechanical. Docs, config, renames, file moves, deleting code with no callers, running a check and reporting it.
- **standard**: a feature or refactor with a clear spec and an existing pattern to follow, including multi-file mechanical edits.
- **hard**: a wrong change can pass its tests silently, or the cause is unknown. A bug fix with no known root cause, performance work, concurrency, the build system, data or history migrations.
- **judgment**: the ticket leaves a design choice open. The `advisor` settles the choice and never implements. Then re-tier the ticket by what it touches, and dispatch that tier's subagent to build it.

## Routing rules

- Tier a ticket by what it touches, not by how long it is. A short ticket in a hard area is hard.
- When two tiers fit, take the higher one.
- If a ticket's subagent fails its acceptance twice, re-dispatch it one tier higher. Never retry it at the same tier. `judgment` is never a step up: above `hard`, the `advisor` names the cause first.
- If a `hard` implementer fails twice, don't re-dispatch it until the `advisor` has named the cause.
- If a merger can't finish a merge cleanly, re-dispatch it as `merger with conflicts`.
- `implementer` always runs on `opus`. Only its effort changes by role and tier.
- A running subagent keeps its model. A new tier applies from the next dispatch.
- A trivial, well-specified job that fits no role above (a lookup, a small or repetitive edit, a log read, one job submit and its pass line) goes to `fast-worker`.
