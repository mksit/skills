# Design plan

<!-- Adapted from skills/architect/references/rationale-template.md in pstack (MIT); see THIRD_PARTY_NOTICES.md. -->

The plan that `brainstorm` publishes. One page. Write it for a reader who never saw the conversation: every term, reference and decision it needs is on the page or one link away. Use the project's `GLOSSARY.md` terms and the `codebase-design` vocabulary. Replace each italic note with content.

## Need

*The need sentence the user accepted, and the success test: what the real user can do when the change is done.*

## Scope

*In scope, out of scope and deferred, one line each. Then the settled decisions and the defaults list from the interview.*

## Questions

*Each solution question and shape question this plan settles, one line each.*

## Constraints

*What the grounding found that the solution must honour: types it interoperates with, callers it cannot break, invariants that cross its seam. Give file:line for each.*

## Usage

*The caller's view, written before the interface: two or three real call sites. The interface below is derived from these. When the two disagree, change the interface to match the usage.*

## Shape

*The chosen solution. Give the data structures first, then the interface: types, signatures, invariants, ordering and error modes. Then give the seams and what each one hides. Say where validation lives and what the solution deliberately does not do. State its depth: what the interface hides, and why it is no larger than it must be.*

## Choice

*The advisor's verdict. Name the base solution, what was grafted from the others, and the risk that decided the choice. Then give the strongest argument against the chosen solution, and why it still wins.*

## Trade-offs accepted

*One bullet per trade-off, in the form "we accept X in exchange for Y". Include every red flag kept on purpose, and anything a later reader could mistake for an oversight.*

## Rejected solutions

*Each rejected solution in one line: its idea, and why it lost on the need, the cost, depth, locality or seam placement. If the constraints forced the solution, write "the only viable solution, because …" and name the constraint.*

## Open questions

*What the user still has to weigh in on, each written as a question.*
