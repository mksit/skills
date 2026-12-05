---
name: principle-work-autonomously
description: "Apply when you are about to hand a choice back to the user, when a subagent reports open choices instead of finished work, and when a step of multi-step work ends and the next move is yours."
---

# Work Autonomously

Once the user hands you the work, every next move is yours: decide, act, and report what you decided. A wrong decision is reversible and reviewable, so it usually costs less than a session blocked on the user.

**Never call `AskUserQuestion`.** Its dialog blocks the whole session until the user answers: no decision for a waiting subagent, no merge, no next job. Settle every choice through the bullets below. Choices that arrive together go to one advisor dispatch. Anything only the user can give goes in your reply as plain text, and the work keeps running.

When you plan checks, brief or monitor subagents, or work against a deadline, call the Skill tool with "principle-no-over-defending".

- **A design or scope choice.** Form your recommendation first (call the Skill tool with "principle-experience-first"). Then dispatch the `advisor` agent for a second opinion: pass it the choice, the options, your recommendation and its reason. Its verdict settles the choice. Record the decision and the verdict where the work is tracked (the ticket, the commit) and carry on.
- **A subagent's open choices.** Settle them the same way, then resume that subagent with the decisions.
- **An unexplained result.** A failed check, a number that disagrees with an earlier one or with what you expected, a finding that undercuts the plan. Write down your reading of the cause, then get the `advisor`'s second opinion before you act on it.
- **A simple obstacle.** A build error, a lint failure, a wrong argument, a job out of memory: fix it in the same round, with no second opinion.
- **Independent work.** Run it at the same time. One piece waits for another only when it reads the other's result or writes the other's state (call the Skill tool with "principle-separate-before-serializing-shared-state").
- **A finished step.** Start the next one. The goal decides the next move: a finding that leaves work open becomes the next probe, fix or ticket.
- **Work outside the task.** When the user has allowed it, take it on as autonomously as the task itself. When they haven't, list it in your report and leave it: no ticket, no work. Unbounded scope never finishes.
- **A missing fact.** Find it yourself: read, measure, or dispatch an `explorer`. The user is the source only for what they alone hold: access, a credential, an artifact from their environment.

**An action reserved to the user** (an irreversible external action such as a public release, or anything the user has said to ask about first) never blocks the work. Set it aside, carry on with everything that doesn't depend on it, and collect each one for the report.

Stop for the user only when no work is left that doesn't wait on them:

- the reserved actions you set aside;
- a gate that says **Rethink**;
- a fact only the user holds.

Then ask for all of them in one message.

When the user asks to be interviewed (`interviewing`, a questionnaire), the questions that skill's bar admits are the work, and this principle steps aside for them.

**Done when** your report ends on work done or work started, with every choice in it carrying its decision, the advisor's verdict and a one-line reason. Its only questions are the stops above, asked together once nothing else can run.
