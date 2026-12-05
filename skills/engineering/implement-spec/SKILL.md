---
name: implement-spec
description: "Implement the result of /to-spec in code."
disable-model-invocation: true
---

You have been provided a spec. This spec should have tickets associated with it, describing how to implement the spec.

The issue tracker should have been provided to you. If not, tell the user to run `/setup-mksit-skills`.

The **model routing** (`.agents/docs/models.md`, named in the `## Agent skills` block) should also have been provided. It routes each subagent role, and each ticket's **tier**, to a subagent with a model and effort. Dispatch the subagent it names, and pass its `model` and `effort` on every dispatch. If there is no model routing, dispatch each agent on the default model its definition sets, and tell the user once that `/setup-mksit-skills` can add one.

The goal is the entire spec implemented on a single **integration branch**, with every ticket resolved the way the issue tracker closes work.

The tickets are not a list of steps. They are a **task graph** with blocking relationships between them. This means there is always a **frontier** of tickets which are ready to be grabbed.

Start every subagent with a fresh context window. Dispatch each one as the plugin's role agent named below. The `explorer` agent reads, the `implementer` agent changes the repo, the `fast-worker` agent builds a trivial ticket, and the `advisor` agent judges. Never dispatch a general-purpose subagent. If your harness doesn't have the plugin's agents, stop and tell the user to install the plugin. The role agent already carries the standing rules, so the brief only needs the pointers and what's different about this ticket. Write every brief by [`brief-rules.md`](brief-rules.md) (the template, measuring, and the rules the brief binds), and point the subagent at it by its absolute path.

Communication to and from subagents should be sparse. Communicate primarily through **context pointers**: to the spec, tickets, research notes, and previous commits. Don't duplicate information already available via pointers.

**Implementer subagents** should be run in the background where possible for maximum concurrency.

## Autonomy

Work **autonomously** until the spec is complete: take the whole graph through to the final gate, and make every decision inside the spec's scope yourself. Call the Skill tool with "principle-work-autonomously"; it settles choices and names the only stops. On top of it:

- Found work joins the graph only if one of the spec's acceptance criteria can't pass without it. Any other found work goes in the closing report for the user, unless they have allowed work outside the spec. The graph never grows past the spec.
- For `tdd`, treat the spec's seams as pre-agreed. When the spec is missing a seam, have the advisor agree it.
- Every decision you take, and every unexplained result, gets the advisor's second opinion before you act on it, as "principle-work-autonomously" says. That includes a subagent's decisions for the dispatcher, a scope change, and a number that disagrees with an earlier one.
- In the closing report, list every design decision with the advisor's verdict on it, every ticket you opened, and the found work you left, so the user can review them in one pass.

## Steps

1. Read the spec and tickets to understand the task graph. If a ticket leaves a design choice open, it is a `judgment` ticket: the `advisor` settles it before dispatch, as **Autonomy** says. Give each ticket a tier from the model routing, based on what it touches, not how long it is.

2. (optional) Use an **exploration subagent** (the `explorer` agent, in the `exploration` role) to conduct any exploration required by the tickets - relevant codebase files or external documentation. Ensure the exploration subagent can save files - it should save its markdown notes in a directory outside the repo, accessible by all future subagents. This lets **implementer subagents** focus on implementation rather than exploration.

3. Create the integration branch. If the issue tracker closes work through PRs, or the user asks for one, open a draft PR after the first merge in step 5 (a branch with no commits ahead of main can't open one), marked as closing the spec and tickets.

4. Use a fresh **implementer subagent** for each ticket (the subagent its tier names: `fast-worker` for `trivial`, `implementer` otherwise), each in its own worktree on its own branch (see "principle-separate-before-serializing-shared-state"), running on the model for its ticket's tier. If an implementer fails its ticket twice, call the Skill tool with "principle-attack-the-premise", then re-dispatch it one tier higher. Never retry it at the same tier. If a `hard` one fails twice, wait until the advisor has named the cause before you re-dispatch it. Never run an implementer on Fable. Each implementer subagent:
   - confirms its worktree is based on the integration branch before starting, and resets onto it if not;
   - builds the ticket (an `implementer` calls the Skill tool with `tdd`; a `fast-worker` makes the stated change and runs the ticket's check);
   - merges the integration branch tip into its own branch before reporting done

5. Once an **implementer subagent** completes, send the decisions and open items in its report to the `advisor` for a second opinion, in one dispatch, before you act on them. Then merge its work to the integration branch with a **merger subagent** (the `implementer` agent with a merge brief, in the `merger` role). If it can't finish the merge cleanly, re-dispatch it in the `merger with conflicts` role, with a brief that lets it resolve conflicts. Call the Skill tool with "principle-prove-it-works" before you update the frontier.

6. If this changes the **frontier** of available tickets, kick off more **implementer subagents** to work on the new tickets. This allows for maximum concurrency.

7. Once all tickets are complete, call the Skill tool with "principle-prove-it-works" on the integration branch head. Then call the Skill tool with `code-review` on the integration branch. Use its merge-base with the default branch as the fixed point, and this spec as the spec. Fix all issues raised by the code review in a single fresh **implementer subagent** (in the `review fix implementer` role).

8. Dispatch the advisor as the **final gate**. Give it the integration branch's diff against the spec, and the verification evidence. If it says **Fix first**, fix every item in one fresh **implementer subagent** (in the `review fix implementer` role), then run this step again. If it says **Rethink**, stop and take its reason to the user. This step is done when the advisor says **Ship**.

9. If a draft PR exists, mark it ready for review. Otherwise, resolve each ticket the way the issue tracker closes work. Report the integration branch, with the closing list from the Autonomy section.

10. Clean up all **implementer subagent** worktrees.
