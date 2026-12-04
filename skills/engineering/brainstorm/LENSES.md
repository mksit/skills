# Lenses

<!-- The lens critique and the cold reader follow the Goldfish reviews of the Elephant-Goldfish Model (google/elephant-goldfish-model, Apache-2.0); see THIRD_PARTY_NOTICES.md. The text here is written for this repo. -->

A lens is one question a critic asks of every solution in the arena. Each critic is an `explorer` with a fresh context window. It gets the scope statement, the grounding, every solution and one lens, and nothing from the conversation.

## Picking lenses

Pick two to four lenses, each one whose answer can change which solution wins. Take **Contradiction** whenever the need names two goals that pull against each other (speed and accuracy, size and latency). Take **Reuse** whenever a solution adds a new module, tool or format. Skip a lens that every solution passes by construction.

## The critic's brief

Every critic brief says:

- Critique first. Look for what is wrong, missing or risky before anything else. Do not praise.
- Back every finding with evidence: `file:line`, a measured number, or a primary source. A finding without evidence is a question, and is marked as one.
- "No finding under this lens" is a valid report. Do not invent a finding to fill the report.
- Compare the solutions. A finding that hits every solution equally changes no choice: report it once, as a risk of the change.

Each finding reports:

1. **Severity**: blocker (the solution fails the need or breaks a constraint), major (it costs enough to change the choice), or nit.
2. **Solutions hit**: which solutions, by name.
3. **The challenge**: what fails, and under what input or load.
4. **The evidence.**
5. **What removes it**: the smallest change to the solution that clears the finding, or "none".

## Reuse

Does this need new code now? Search the repo and its dependencies for a module, library or tool that already meets most of the need. Flag abstractions, options and hooks built for a need the scope statement does not name, and optimisations with no measured bottleneck behind them.

## Cost

What does each solution cost at the scale the need names: run time, memory, hardware time, build time, tokens, money? Give numbers or the measurement that would produce them, never adjectives. Name the resource each solution runs out of first.

## Compatibility

What does each solution break? Look at existing callers, stored data, serialized formats, configuration, other branches in flight and other people's code. Say how each solution moves the old state to the new one, and how it rolls back halfway through.

## Upkeep

What will each solution cost to change in two years? Look for coupling between modules that change for different reasons, state machines that grow a case per feature, and the pattern the next contributor will copy. Assume that contributor is an agent that sees only the files it opened.

## Contradiction

Which trade-off does each solution accept as unavoidable: X improves only if Y gets worse? First check that the contradiction is real. A physical or theoretical bound is a constraint, not a contradiction; say so and stop. For a real one, propose one to three ways to remove it, each with the new cost it brings:

- **Split** the part that needs X from the part that needs Y, so each gets its own.
- **Take out** the part that interferes, into its own place.
- **Do it in advance**: compute, allocate or record before the time-critical path.
- **Prepare the fallback** before it is needed.
- **Invert** who drives: pull instead of push, the callee instead of the caller.
- **Adapt to the load**: change behaviour with the input instead of fixing it for the worst case.
- **Use the liability as a signal**: turn the failure or the cost into information the system acts on.
- **Add an intermediary** between the parts that contend.
- **Make it disposable**: replace a long-lived stateful part with a cheap one that is thrown away.

Then state the ideal result: the solution that delivers the need with no added cost, even when it is out of reach, so the gap to it is visible. If no solution accepts a false trade-off, report "no false trade-off".

## Operability

How does someone find out that each solution has failed, and why? Look at errors, counters, logs and the first question an investigator asks. Take this lens for services, long runs and anything that fails far from its cause.

## Usability

How does a caller use each solution: the command, the call or the configuration? Check it against the conventions the repo already uses, and check that every error tells the caller what to do next. Take this lens when the change has a human or tool-facing interface.
