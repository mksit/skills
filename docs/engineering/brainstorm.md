## What it does

`brainstorm` takes a change from an idea to a **design plan** on your issue tracker. It runs two phases in one session. The **scope** phase interviews you until you and the [agent](https://www.aihero.dev/ai-coding-dictionary/agent) agree on what the real user needs and where the change stops. The **design** phase then settles the shape: the modules, interfaces, data shapes and seams. It writes no implementation and changes no code.

The defining constraint is that the subject is the user's **need**, not the idea you brought. Your idea is one way to meet that need, so it enters the design phase as one candidate among several, and it has to win there. The interview settles what and why, and designs nothing. Every question about a solution or a shape waits for the design phase, where whole alternatives compete in one **arena**.

It still asks as little as it can. What the code and docs settle becomes a recorded default. Only the consequential, hard-to-reverse or user-only decisions reach you, at most three a round, each with options and a recommended answer. The interview itself is [interviewing](https://aihero.dev/skills-interviewing); this page covers what the need-first opening, the arena and the repo grounding add.

It is **[stateful](https://www.aihero.dev/ai-coding-dictionary/stateful)**. When a term resolves, the skill writes it to `GLOSSARY.md` at once. When a decision is hard to reverse, surprising without context and a real trade-off, it writes an ADR. With no repo in the working directory, it skips the docs and the glossary writing, and still opens on the need.

## When to reach for it

You invoke this by typing `/brainstorm`, and the agent won't reach for it on its own. No other skill calls it either, so typing it is the only way in.

Reach for it at the start of a change when you have an idea but have not yet checked it against what the user really needs, or when you want the shape of a change designed twice before anyone builds it. It is the single-session tool. Skip it when the shape is already clear, such as a bug with a known cause or a rename.

| What you have | Reach for |
| --- | --- |
| An idea you can settle in one session, in a repo or with no repo at all | `brainstorm` |
| An effort too big to hold in one session | [wayfinder](https://aihero.dev/skills-wayfinder) |
| A repo with no domain docs, and no particular feature in mind | [domain-modeling](https://aihero.dev/skills-domain-modeling), aimed at the repo |
| A decision blocked on knowledge in someone else's head | [to-questionnaire](https://aihero.dev/skills-to-questionnaire) |

The wayfinder split comes down to session count: `/brainstorm` for single-session planning, `/wayfinder` for multi-session planning.

## Prerequisites

The design plan is published as an issue, so [setup-mksit-skills](https://aihero.dev/skills-setup-matt-pocock-skills) must first configure an issue tracker for this repo. The skill keeps nothing else on disk for itself: its [subagents](https://www.aihero.dev/ai-coding-dictionary/subagent) report back in the conversation and leave no notes files.

The skill also writes into your repo, so you need to be somewhere it is safe to write. Resolved terms go to `.agents/docs/GLOSSARY.md`, or to the relevant context's `src/<context>/.agents/docs/GLOSSARY.md` when an `.agents/docs/GLOSSARY-MAP.md` marks a multi-context repo. Decisions go to `.agents/docs/adr/`. Both are created only when needed, so you set up nothing in advance.

It needs three other skills present, because its own `SKILL.md` delegates to them: [interviewing](https://aihero.dev/skills-interviewing) supplies the interview, [domain-modeling](https://aihero.dev/skills-domain-modeling) supplies the writing, and [codebase-design](https://aihero.dev/skills-codebase-design) supplies the design vocabulary.

## Scope, then design

| Phase | What it settles | It ends when |
| --- | --- | --- |
| **Scope**: the need | Who the real user is, the job they need done, how they cope today, and what success looks like. The agent reads what the repo holds first, then asks you what only you know. | You accept one sentence that states the need and names no solution. |
| **Scope**: the boundary | What any solution must do and must not touch. Each decision lands **in scope**, **out of scope** or **deferred** (wanted, but not in this change). A choice between solutions, or a question about a module or an interface, is written down for the arena and not asked. | You accept the **scope statement**: the need, the boundary, the success test, your idea as one candidate, the defaults list, and the open solution and shape questions. |
| **Design** | Every solution question and shape question in the scope statement, in one design. | You accept the chosen solution, and the design plan is on the issue tracker. |

The design phase starts only from an accepted scope statement. If you push back on the shape, it goes back to the grounding step. If you push back on the need or the boundary, it reopens that level of the scope phase, posts the changed statement, and starts the design again.

## One arena, designed twice

The design phase follows Ousterhout's "design it twice": the first solution is unlikely to be the best, so every plan weighs at least two. It runs in this order:

1. **Ground.** An explorer subagent reads every module the change touches, with its callers and the constraints a new shape must honour.
2. **Frame.** You get the problem space: the need, the boundary, the constraints and a rough sketch. The sketch is not a proposal.
3. **Arena.** The `brainstorm designers` panel sketches whole solutions in parallel, each under a different constraint: the smallest change, removing the cause of the need, your own idea made as strong as it can be, the smallest interface, the trivial default case, and ports and adapters when a dependency crosses a seam. Each designer writes the caller's usage before the interface.
4. **Screen.** Each solution is checked against a list of design red flags and against the boundary. At the same time, two to four **lens critics** attack every solution, one lens each: reuse, cost, compatibility, upkeep, contradiction, operability or usability, whichever can change the choice. A blocker drops or revises a solution. Work outside the boundary gets cut back.
5. **Choose.** `advisor` picks a base solution, names what to graft from the others, names the risk that decides the choice, and states the strongest argument against its pick.
6. **Agree.** You see the chosen solution with its weaknesses first, the verdict, the strongest argument against it, and why each rejected solution lost.
7. **Cold read.** A **cold reader**, a subagent that never saw the conversation, reads the written plan and restates the need and the shape in its own words. Every mismatch and every guess it had to make is fixed in the plan.
8. **Plan.** The design plan goes to the issue tracker.

The critics and the cold reader follow the Goldfish reviews of the [Elephant-Goldfish Model](https://github.com/google/elephant-goldfish-model): a reviewer with no conversation history sees only what is written, which is exactly what `to-spec` and every implementer will see. A critic that has none of the session's context cannot be talked into the session's assumptions.

This is the only arena in the session. The scope phase sketches no alternatives; it collects the questions the arena answers. When the constraints leave one viable solution, the arena still runs, and the plan says "the only viable solution, because …" and names the constraint.

## The paper trail

| What resolved | Where it lands |
| --- | --- |
| The need, the boundary and the chosen shape | The design plan on your issue tracker: one page, in your project's terms, with the rejected solutions and the trade-offs accepted |
| A term: the project's own word for a thing | `GLOSSARY.md`, inline, the moment it resolves |
| A decision that is hard to reverse, surprising without context, and a real trade-off | An ADR under `.agents/docs/adr/` |
| An agent default | The defaults list in the scope statement, and the design plan |

`GLOSSARY.md` is only a glossary: no implementation details, no [spec](https://www.aihero.dev/ai-coding-dictionary/spec), no scratch notes. An ADR needs all three conditions at once, so most sessions produce none. The design plan is the hand-off: [to-spec](https://aihero.dev/skills-to-spec) and [to-tickets](https://aihero.dev/skills-to-tickets) take the shape and seams from it, so they do not ask you again.

## Common questions

**Should I use this or `/wayfinder`?**
Scope decides it. Use this for anything you can settle in one session. Use [wayfinder](https://aihero.dev/skills-wayfinder) when the effort is too big to hold in one, and it charts the work as a map of decision [tickets](https://www.aihero.dev/ai-coding-dictionary/ticket) first.

**Where did codebase-design's `DESIGN-IT-TWICE.md` go?**
It became this skill's design phase. [codebase-design](https://aihero.dev/skills-codebase-design) now holds only vocabulary, and the parallel designers run here, after you accept a scope statement and before anything is settled.

**I already know what I want to build. Why does it ask about the user?**
Because the idea is one answer to the need, and the need decides whether it is the right one. Your idea goes into the arena as one designer's brief, made as strong as it can be. When it is the best solution, it wins, and you lose one round. When it is not, you find out before anything is built.

**Why doesn't it answer my question about the interface during the interview?**
Because the scope phase designs nothing. A question about a module, an interface, a data shape or a seam is a shape question, and the interview writes it into the scope statement for the arena. You get the answer in the design phase, weighed against other solutions instead of decided on the spot.

**It ran, but no `GLOSSARY.md` and no ADRs appeared.**
Either nothing qualified, because a change with no new vocabulary has nothing to write, or the agent did not load [domain-modeling](https://aihero.dev/skills-domain-modeling). Ask the agent which skills it loaded.

**It asked everything at once, with no recommendations.**
The agent did not load [interviewing](https://aihero.dev/skills-interviewing) and is improvising an interview. Ask which skills it loaded.

**Why does it run more subagents than the designers?**
The designers propose, so they argue for their own solution. The lens critics only attack, one question each, and the cold reader only checks that the plan stands on its own. Picking two to four lenses, not all seven, keeps the cost to the lenses that can change the choice. The `brainstorm critics` and `cold reader` roles in `.agents/docs/models.md` set their models.

**The cold reader asked questions the conversation already answered.**
That is the finding. `to-spec` and the implementers read the plan the same way, without the conversation, so each of those answers belongs in the plan.

**Does the arena work outside Claude Code?**
Only partly. The arena depends on dispatching parallel subagents, and some [harnesses](https://www.aihero.dev/ai-coding-dictionary/harness) can't do that. On such a harness the designers run one after another, which is slower. [Issue #564](https://github.com/mattpocock/skills/issues/564) tracks the portability of parallel subagents.

**Can I point it at an existing repo that has no docs at all?**
Use [domain-modeling](https://aihero.dev/skills-domain-modeling) for that and say "help me document my repo". `brainstorm` opens on a user's need, and documenting a repo has none to design for.

**What should I do when it ends?**
Follow the link to the design plan. When the build spans several sessions, run [to-spec](https://aihero.dev/skills-to-spec) in the same conversation. When it fits one [context window](https://www.aihero.dev/ai-coding-dictionary/context-window), go to [implement](https://aihero.dev/skills-implement).

## It's working if

- The first rounds are about the user and the need, and close on one need sentence that names no solution.
- The interview asks you nothing about modules or interfaces. Those questions appear in the scope statement instead.
- The design phase reads the code before it draws anything, and every constraint it lists comes with a file:line.
- The solutions are whole alternatives, not variants of your idea, with your own idea among them.
- You see why each rejected solution lost, and the strongest argument against the one that won.
- Lens critics report findings with `file:line` or numbers behind them, and "no finding" when a lens finds nothing.
- The published plan reads correctly to someone who never saw the session.
- `GLOSSARY.md` changes *during* the session, term by term, and reads as pure vocabulary.
- Questions the codebase can answer get answered by reading the codebase, not asked of you.
- You see at most three questions a round, each with a recommended option.
- The session ends with a link to one design plan on your issue tracker, with no implementation steps in it.

## Where it fits

`brainstorm` is the head of the main build chain:

```txt
brainstorm → to-spec → to-tickets → implement → code-review → retro
```

Its design plan is the input that [to-spec](https://aihero.dev/skills-to-spec) and [to-tickets](https://aihero.dev/skills-to-tickets) build on, because they take the shape and seams from it without asking you again. Its close neighbours are [interviewing](https://aihero.dev/skills-interviewing), the interview primitive it runs in the scope phase, and [codebase-design](https://aihero.dev/skills-codebase-design), the vocabulary its designers speak. Upstream, [wayfinder](https://aihero.dev/skills-wayfinder) charts efforts too large for one session. When you're unsure which skill or flow fits, [ask-matt](https://aihero.dev/skills-ask-matt) routes you.
