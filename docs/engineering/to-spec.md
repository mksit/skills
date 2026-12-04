## What it does

`to-spec` turns a design plan, or the conversation you have just had, into a **[spec](https://www.aihero.dev/ai-coding-dictionary/spec)** and the **[tickets](https://www.aihero.dev/ai-coding-dictionary/ticket)** that build it. It posts the spec as a comment on the design plan's issue on your tracker, starting with `# Spec`, then breaks the spec into tracer-bullet tickets, each declaring the tickets that block it, and publishes them as sub-issues of that issue. The plan in the issue body stays as it was. The plan, the spec and the tickets share that one issue. With no design plan, the spec becomes a new issue.

It used to be two skills, `to-spec` and `to-tickets`. They are one now because the spec never had a decision of its own for you to make: the only thing you approve is the ticket breakdown.

It does not interview you. When you reach for it, the deciding is already done. So it synthesises what is known (from the thread, the codebase, your `GLOSSARY.md` and ADRs) and does not start a new round of questions. The spec records decisions you already made. It is not a place to make new ones.

## When to reach for it

You invoke this by typing `/to-spec`; the [agent](https://www.aihero.dev/ai-coding-dictionary/agent) won't reach for it on its own.

Reach for it when the build is too big for one agent [session](https://www.aihero.dev/ai-coding-dictionary/session) and must be split across several. That is the whole trigger:

| Where you are | What to run |
| --- | --- |
| You haven't decided anything yet | [brainstorm](https://aihero.dev/skills-brainstorm) first |
| Decided, and the work fits one [context window](https://www.aihero.dev/ai-coding-dictionary/context-window) | [implement](https://aihero.dev/skills-implement): skip the spec |
| Decided, and the work spans several sessions | `/to-spec` |
| A [wayfinder](https://aihero.dev/skills-wayfinder) map has cleared | `/to-spec #<map_issue>` |

## Prerequisites

`to-spec` writes the spec to an issue, so [setup-mksit-skills](https://aihero.dev/skills-setup-matt-pocock-skills) must first configure a tracker and the triage-label vocabulary for this repo. Either kind of tracker works: a real tracker like GitHub, or local markdown files under `.agents/docs/scratch/`, which work with no extra setup.

## The spec is a decision record

The spec exists because context windows end. You settled many things while interview: the shape of the solution, the choices you argued through, and what you deliberately refused. All of that is in one conversation that you are about to clear. The spec keeps it.

So the spec does not validate or decide anything. It records what you decided, in your project's own vocabulary, so a fresh session can pick up the work without you explaining it again. If the spec states something you never said, that is a defect.

## Seams before prose

Before it writes anything, `to-spec` takes the **seams** where the feature will be tested from the design plan on the issue tracker, which you and the advisor already agreed in [brainstorm](https://aihero.dev/skills-brainstorm), and it links that plan from the spec. It prefers existing seams to new ones, and picks the highest seam it can. The ideal number of seams for a change is one.

Other skills use those agreed seams later. [tdd](https://aihero.dev/skills-tdd) works only at seams you agreed in advance. [code-review](https://aihero.dev/skills-code-review) reviews the diff against the spec, so a seam nobody agreed to shows up as a review finding. Both connections go through this document. That is why you should take the seam conversation seriously here, and not leave it for implementation.

## Tickets, read cold

After the spec, `to-spec` drafts the tickets. Each is a vertical slice that fits one fresh [context window](https://www.aihero.dev/ai-coding-dictionary/context-window) and has a **deciding check**, the cheapest check that shows it wrong. A ticket blocks another only when the second needs something the first produces; shared files and shared hardware never make an edge. A wide refactor is sequenced as expand, migrate in batches, contract.

`advisor` reviews the draft first and cuts every check that changes no decision. Then you see the breakdown as a numbered list with a "Blocked by" line on each, and you approve it. This is the one question the skill asks you.

Before anything is published, a **cold reader**, a subagent that never saw the conversation, reads each written ticket with only the spec beside it, as its implementer will. It reports every design choice left to the implementer, every step too vague to act on, and every reference it cannot resolve. Each finding is fixed in the ticket; a choice the spec leaves open goes to `advisor`. You see these fixes only when one changes the breakdown you approved. The idea follows the implementation-readiness review of the [Elephant-Goldfish Model](https://github.com/google/elephant-goldfish-model).

## Common questions

**Where did `/to-tickets` go?**
It is part of this skill since 2.1.0. `/to-spec` writes the spec and then the tickets in one run, in one context window.

**Where did `/to-prd` go?**
It is this skill, renamed in v1.1. "Spec" is now the one term used throughout, and the old `to-prd` slug no longer works, so reinstall under the new name. The old vocabulary is replaced by the pair *spec* and *tickets*. The spec is the destination and the decisions that fix it. The [tickets](https://www.aihero.dev/ai-coding-dictionary/ticket) are the steps that get there. If you change direction, delete the unfinished tickets and keep the spec.

**Why does the spec get `specced`, not `ready-for-agent`?**
Because `ready-for-agent` marks a work order, and the spec is an input. AFK agents that poll for `ready-for-agent` would try to build the whole spec in one run instead of picking up the ticket slices. So the shared issue carries a stage label instead: `planned` while it holds only the design plan, and `specced` once `to-spec` posts the spec comment. The tickets `to-spec` cuts from it get `ready-for-agent`.

**Why keep a spec at all, when the tickets are what gets built?**
Because the tickets are disposable and the spec is not. Each ticket is sized for one fresh context window and then gets closed, while the spec stays as the one place that records the reasoning behind them, and [code-review](https://aihero.dev/skills-code-review) checks the diff against it. On a single-session change that gives you nothing: go from the design plan to `/implement`.

**I just finished a wayfinder map. What do I feed it?**
Give it the main map issue, `/to-spec #<map_issue>`, not the individual decision tickets. [wayfinder](https://aihero.dev/skills-wayfinder) produces decisions spread across a map, not deliverables. `to-spec` collapses them into one document you can build from. If you loop the map straight into `/implement`, you lose that step.

**Is the spec for me to review, or is it just for the agent?**
Mostly for the agent, and it reads that way: complete, dense, and full of references. Read the seams and the out-of-scope section. In those two places, a wrong decision is cheapest to catch now and most expensive to find later. People do complain about reading the whole thing, and there is no summary mode. But if the spec surprises you, the interview was too shallow; the spec is not too long.

**Do I keep the spec frozen once tickets start, or let the agent rewrite it?**
Nothing keeps it in sync. In practice it is a snapshot of what you knew at that moment, and it goes out of date the first time implementation teaches you something. Treat it as disposable after the work ships. Your `GLOSSARY.md` and ADRs are the files meant to last. If you learn something during implementation that should last, put it there, not in an edited spec.

**My work is a refactor or a module boundary, not a feature. Does the template fit?**
Less well, and this is a known limitation. The template relies heavily on user stories, which do not fit architectural work. You end up writing stories nobody asked for around decisions that are really about interfaces and invariants. Use the implementation-decisions and testing-decisions sections instead. Record the lasting architectural decisions as ADRs through [brainstorm](https://aihero.dev/skills-brainstorm), not in the spec.

**Will it check the tracker for related work, or cite the ADRs it's respecting?**
No to both. It reads and follows the ADRs for the area it touches, but it does not link them. It also does not search the tracker for overlapping issues before it writes, so a spec can duplicate work that someone already filed, and nothing warns you. If the area is busy, search the tracker yourself first.

**My spec is very large. Will the tickets still see all of it?**
The tickets are cut in the same context window that wrote the spec, so the skill never fetches the spec back from the tracker. The cold reader does fetch it; a tracker may not return a very large spec in full, so keep the spec to decisions and leave the detail to the design plan it links.

## It's working if

- It starts writing instead of asking you a new round of questions.
- Its seams are the ones in the design plan; it does not redesign them or ask you about them again.
- It uses your project's nouns, not generic product-management boilerplate.
- You remember making every decision in it. It invented nothing to fill a section.
- The only question it asks is whether the ticket breakdown is right.
- Every published ticket names its blocking edges and its deciding check, and leaves no design choice to its implementer.
- The out-of-scope section lists real things. The things you refused are usually the most useful lines on the page.

## Where it fits

`to-spec` is a step in the main build chain, but only on the multi-session branch of it:

```txt
brainstorm → to-spec → implement → code-review → retro
```

Upstream, [brainstorm](https://aihero.dev/skills-brainstorm) makes the decisions and settles the shape in its design plan; this skill only records both, and a finished [wayfinder](https://aihero.dev/skills-wayfinder) map joins the chain here. Downstream, [implement-spec](https://aihero.dev/skills-implement-spec) builds the tickets as a task graph, or [implement](https://aihero.dev/skills-implement) builds them one at a time. When you're unsure which skill or flow fits, [ask-matt](https://aihero.dev/skills-ask-matt) routes you.
