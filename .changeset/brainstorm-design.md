---
"mksit-skills": minor
---

`brainstorm` now takes an idea all the way to a design plan, in two phases. The scope phase is the interview: it settles the real user's need in one sentence, then the boundary (in scope, out of scope, deferred), and ends on a scope statement the user accepts. The design phase grounds the change in the code it touches, has the `brainstorm designers` panel sketch whole solutions in parallel (the user's own idea is one of them), screens them against design red flags and the scope boundary, and has `fable-advisor` choose. There is one arena per session, in the design phase; the old round of alternative directions during the interview is gone. It publishes one design plan to the issue tracker and writes no implementation.

The main flow is now `brainstorm → to-spec`. `interviewing` settles what and why and designs nothing: it writes down every shape question (a module, an interface, a data shape, a seam) and hands them back to the skill that ran it. `to-spec` and `to-tickets` take their shape and seams from the design plan, and call no design skill. The design-it-twice pattern moves out of `codebase-design` into `brainstorm`, so `codebase-design` is vocabulary only. The model-routing role `design-it-twice designers` is renamed `brainstorm designers`.

`brainstorm` now reads the model routing (`.agents/docs/models.md`) before its first dispatch and passes each role's model and effort: `exploration` for the grounding analyst, `brainstorm designers` for the panel and `fable-advisor` for the advisor. A subagent whose role the routing names never inherits the dispatching session's model.
