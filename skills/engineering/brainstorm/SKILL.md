---
name: brainstorm
description: Interview the user to fix the need and scope of a change, then design it: ground it in the code, sketch radically different solutions in one parallel arena, screen them, and have the advisor choose. Returns a design plan.
disable-model-invocation: true
---

# Brainstorm

`brainstorm` takes a change from an idea to a design plan, and ends before the spec:

```
brainstorm (scope → design) → to-spec
```

The **scope** phase is an interview. It settles **what** and **why**, and designs nothing. The **design** phase settles **how**: the modules, interfaces, data shapes and seams. It holds the session's one **arena**: a panel of designers that sketch whole alternatives in parallel, and an advisor that chooses. The output is one **design plan**, the input `to-spec` takes. `brainstorm` writes no implementation and changes no code.

The issue tracker should have been provided to you. If not, tell the user to run `/setup-mksit-skills`. Everything `brainstorm` keeps lives on the issue tracker or in the conversation. Subagents return their findings in their reports, so their briefs name no notes file. Start every subagent with a fresh context window.

The **model routing** (`.agents/docs/models.md`, named in the `## Agent skills` block) should also have been provided. Read it before the first dispatch. It names the subagent, model and effort for each role `brainstorm` dispatches: `exploration` for the grounding explorer, `brainstorm designers` for the panel (one designer per model, in turn when there are more constraints than entries), and `advisor` for the advisor. Dispatch the role's subagent, and pass its `model` and `effort` on every dispatch. If there is no model routing, dispatch each agent on the default model its definition sets, and tell the user once that `/setup-mksit-skills` can add one.

Before the first question, read what `.agents/docs/domain.md` lists under **Before exploring**, in its order: the issues on the area, newest first, then the glossary and the ADRs. If that file doesn't exist, read `.agents/docs/GLOSSARY.md` and the ADRs that touch the area. A missing file is not a gap to mention. Call the Skill tool for "interviewing", "domain-modeling" and "codebase-design". When the working directory holds no repo, skip the documentation and call the Skill tool for "interviewing" only.

## Phase 1: Scope

The interview's **subject** is the real user's **need**. The idea the user brought is one way to meet it; the arena weighs it against the others in Phase 2. Run the interview as interviewing directs. Its decision tree starts with these two levels, in this order.

1. **The need.** Who the real user is, the job they need done, how they cope today, and what success looks like to them. Read what the repo holds on it first (issues, docs, the code that serves that user today); what only the user knows is a question. **Done when:** you can state the need in one sentence without naming a solution, and the user accepts that sentence.

2. **The boundary.** Settle what any solution must do and must not touch. Each decision lands on one side: **in scope**, **out of scope**, or **deferred** (wanted, but not in this change). A choice between solutions is not a boundary decision: write it down as a **solution question** for the arena. A question about a module, an interface, a data shape or a seam is a **shape question** for the arena too. Neither goes to the user here.

Then post the **scope statement**:

- the need sentence;
- in scope, out of scope and deferred, one line each;
- the success test: what the real user can do when the change is done;
- the idea the user brought, as one candidate, not a decision;
- the settled decisions and the defaults list;
- every solution question and shape question.

Word the question so "yes" accepts the statement. **Done when:** the user accepts the scope statement. Phase 2 starts only from an accepted statement.

## Phase 2: Design

Phase 2 settles every solution question and shape question in the scope statement, in one design. The first solution is unlikely to be the best (Ousterhout, "design it twice"), so the plan always weighs at least two.

1. **Ground.** Dispatch an `explorer` subagent (role `exploration`) to read every module the change touches. For each module, it reports:
   - file:line and what the module does today;
   - its callers;
   - the dependency category, per `codebase-design`'s DEEPENING.md;
   - the constraints a new shape must honour: types it interoperates with, callers it can't break, invariants that cross its seam.

   A shape built on a module nobody read is refuted by the first test. Skip this step only for greenfield work with nothing to integrate. **Done when:** every module the change will touch is listed with its file:line.

2. **Frame.** Write the problem space for the user: the need, the boundary, the constraints, the dependencies, and a rough sketch that makes the constraints concrete. The sketch is not a proposal. Post it, then go straight to step 3, so the user reads it while the arena works. **Done when:** the frame is posted.

3. **Arena.** Dispatch the `brainstorm designers` panel in parallel: one `explorer` agent per model the role names. Each designer produces one whole solution under its own constraint:
   - "The smallest change that meets the need."
   - "Remove the cause of the need, so the user no longer has it."
   - "The idea the user brought, made as strong as it can be."
   - "Minimise the interface: one to three entry points. Maximise leverage per entry point."
   - "Optimise for the most common caller: make the default case trivial."
   - If a dependency crosses a seam: "Design around ports and adapters."

   Each brief carries the scope statement, the grounding, the `codebase-design` vocabulary, and the project's `GLOSSARY.md` terms. Each designer returns these, in this order:
   1. what the real user gets, which part of the need it meets, and what it gives up;
   2. the caller's usage: two or three real call sites;
   3. the interface derived from that usage: types, signatures, invariants, ordering, error modes;
   4. what the implementation hides behind the seam;
   5. the dependency strategy and its adapters;
   6. the cost, and the trade-offs: where leverage is high and where it is thin.

   The solutions must be whole alternatives, not variants of one solution. **Done when:** at least two structurally distinct solutions are in hand. If two converge, dispatch one again with a sharper constraint.

4. **Screen.** Check every solution against [RED-FLAGS.md](RED-FLAGS.md) and against the scope statement's boundary. Revise or drop a solution that trips a flag, and say which flag. A solution that covers out-of-scope or deferred work gets cut back to the boundary, unless the user reopens it in step 6. **Done when:** every surviving solution is clean and inside the boundary, or its flag is named as an accepted trade-off.

5. **Choose.** Dispatch the `advisor` agent with the scope statement, the grounding, the surviving solutions and the constraints. It compares them on how well each meets the need, what each costs, and their depth, locality and seam placement. It picks a base, names what to graft from the others, and names the risk that decides the choice. **Done when:** one solution is chosen, with its reason.

6. **Agree.** Show the user the chosen solution, the advisor's verdict, and each rejected solution with the reason it lost. Word the question so "yes" accepts the chosen solution. Pushback on the shape is new grounding: take it back to step 1. Pushback on the need or the boundary reopens that level of Phase 1: settle it there, post the changed scope statement, then return to step 1. **Done when:** the user accepts a solution.

7. **Plan.** Write the design plan per [DESIGN-PLAN.md](DESIGN-PLAN.md) and publish it to the issue tracker with the `planned` stage label (see the tracker doc's **Stage labels**). `to-spec` and `to-tickets` take the shape and seams from it. A decision that should outlive the spec also becomes an ADR (call the Skill tool with "domain-modeling"). **Done when:** the plan is on the issue tracker, and you give the user its link and point to `to-spec` as the next step.

## When constraints force the solution

Sometimes the grounding leaves only one viable solution. Run the arena anyway: a designer that cannot find a second solution is the evidence. The plan then says "the only viable solution, because …", and names the constraint that rules out the others.
