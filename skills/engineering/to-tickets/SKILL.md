---
name: to-tickets
description: Break a plan, spec, or the current conversation into a set of tracer-bullet tickets, each declaring its blocking edges, published to the configured tracker (edges as text in one file per ticket locally, or native blocking links on a real tracker).
disable-model-invocation: true
---

# To Tickets

Break a plan, spec, or conversation into a set of **tickets**: tracer-bullet vertical slices, each declaring the tickets that **block** it.

The issue tracker and triage label vocabulary should have been provided to you. If not, tell the user to run `/setup-mksit-skills`.

## Process

### 1. Gather context

Work from whatever is already in the conversation context. If the user passes a reference (a spec path, an issue number or URL) as an argument, fetch it and read its full body and comments.

When the work is a plan or a conversation, take its shape from the design plan on the issue tracker. A spec carries its shape already.

### 2. Explore the codebase (optional)

If you have not already explored the codebase, do so to understand the current state of the code. Ticket titles and descriptions should use the project's domain glossary vocabulary, and respect ADRs in the area you're touching.

Look for opportunities to prefactor the code to make the implementation easier. "Make the change easy, then make the easy change." To find it, call the Skill tool with "principle-redesign-from-first-principles".

### 3. Draft vertical slices

Break the work into **tracer bullet** tickets.

<vertical-slice-rules>

- Each slice cuts a narrow but COMPLETE path through every layer (schema, API, UI, tests): vertical, NOT a horizontal slice of one layer
- A completed slice is verifiable on its own by its **deciding check**: the smallest, cheapest check that shows its deliverable wrong (a unit test, a small or checked-in input). Each acceptance criterion is an observable output of that check
- A slice runs an expensive check (real hardware, a long run, a real end-to-end execution) only when that run's result is the slice's deliverable. A slice that builds a tool proves the tool runs; the first real use of the tool happens in the slice that needs its result
- The **full suite** runs once, on the integration head after the last ticket, never inside a ticket
- Each slice is sized to fit in a single fresh context window
- Any prefactoring should be done first. To find it, call the Skill tool with "principle-subtract-before-you-add": each subtraction is its own ticket and blocks the tickets that add, except in a wide refactor, whose subtraction is the contract step

</vertical-slice-rules>

Give each ticket its **blocking edges**. A blocks B only when B needs something A produces (an API, data, or a decision) before B can be written. File overlap, merge conflicts, shared hardware and the order of checks never make an edge: conflicts are resolved at merge, and hardware is scheduled when jobs are submitted. A ticket with no blockers can start immediately.

When a new API replaces an old one, call the Skill tool with "principle-migrate-callers-then-delete-legacy-apis" first. Use expand–contract below only when no single wave can land green.

**Wide refactors are the exception to vertical slicing.** A **wide refactor** is one mechanical change (rename a column, retype a shared symbol) whose **blast radius** fans across the whole codebase, so a single edit breaks thousands of call sites at once and no vertical slice can land green. Don't force it into a tracer bullet; sequence it as **expand–contract**. First expand: add the new form beside the old so nothing breaks. Then migrate the call sites over in batches sized by blast radius (per package, per directory), each batch its own ticket blocked by the expand, keeping CI green batch to batch because the old form still exists. To plan the batches, call the Skill tool with "principle-build-the-lever". Finally contract: delete the old form once no caller remains, in a ticket blocked by every migrate batch. When even the batches can't stay green alone, keep the sequence but let them share an integration branch that all block a final integrate-and-verify ticket; green is promised only there.

### 4. Quiz the user

First, dispatch the `advisor` agent on the draft breakdown: its slices, sizes, blocking edges and each ticket's deciding check. The advisor cuts every check that changes no decision, and moves every expensive run to the ticket that needs its result. Fold its verdict in, and tell the user what it changed.

Present the proposed breakdown as a numbered list. For each ticket, show:

- **Title**: short descriptive name
- **Blocked by**: which other tickets (if any) must complete first
- **What it delivers**: the end-to-end behaviour this ticket makes work

Ask the user:

- Does the granularity feel right? (too coarse / too fine)
- Are the blocking edges correct: does each ticket only depend on tickets that genuinely gate it?
- Should any tickets be merged or split further?

Iterate until the user approves the breakdown.

### 5. Readiness read

Write each approved ticket in full, by the template below. Then dispatch one `explorer` (role `cold reader` in the model routing) with a fresh context window. Its brief holds the ticket texts, a pointer to the spec or plan, and nothing from the conversation: it reads them as the implementer will. For each ticket it reports, with the ticket's line:

- every design choice the ticket leaves to the implementer (an interface, a data shape, an error strategy, which of two approaches);
- every step too vague to act on: the implementer cannot tell what to change, where, or how it shows the change is right;
- every term or reference it cannot resolve from the ticket, the spec and the repo.

Fix each finding in the ticket. A choice the spec or plan settles goes into the ticket as that decision. A choice neither settles goes to the `advisor`, and its answer goes into the ticket. Show the user the changes only when one changes the approved breakdown (a ticket split, merged, or a new blocking edge). **Done when:** every finding is fixed in its ticket.

### 6. Publish the tickets to the configured tracker

Publish the approved tickets. **How** depends on the tracker `/setup-mksit-skills` configured; the tickets are the same either way, only the shape of the blocking edges changes:

- **Local files** → write one file per ticket under `.agents/docs/scratch/<feature-slug>/issues/<NN>-<slug>.md`, numbered from `01` in dependency order (blockers first). Each file's "Blocked by" lists the numbers/titles it depends on. Use the per-ticket file template below: one ticket per file, never a single combined file.
- **A real issue tracker (GitHub, Linear, …)** → publish one issue per ticket in dependency order (blockers first) so each ticket's blocking edges can reference real identifiers. Use the platform's native blocking relationship where it has one; otherwise set each ticket's "Blocked by" to the blocking issues. If the source was an existing issue, make each ticket its sub-issue (tracker doc's operation). Apply the `ready-for-agent` triage label unless instructed otherwise; the tickets are agent-grabbable by construction.

Work the **frontier**: any ticket whose blockers are all done. For a purely linear chain that means top to bottom.

Do NOT close or modify any parent issue.

<local-ticket-template>

# <NN>: <Ticket title>

**What to build:** the end-to-end behaviour this ticket makes work, from the user's perspective, not a layer-by-layer implementation list.

**Blocked by:** the numbers/titles of the tickets that gate this one, or "None (can start immediately)".

**Status:** ready-for-agent

- [ ] Acceptance criterion 1
- [ ] Acceptance criterion 2

</local-ticket-template>

<issue-template>

## Parent

A reference to the parent issue on the tracker: the issue that holds the design plan and its spec (if the source was an existing issue, otherwise omit this section).

## What to build

The end-to-end behaviour this ticket makes work, from the user's perspective, not layer-by-layer implementation.

## Acceptance criteria

- [ ] Criterion 1
- [ ] Criterion 2

## Blocked by

- A reference to each blocking ticket, or "None (can start immediately)". Omit this section when blockers were set as native edges.

</issue-template>

In either form, avoid specific file paths or code snippets: they go stale fast. Exception: if a prototype produced a snippet that encodes a decision more precisely than prose can (state machine, reducer, schema, type shape), inline it and note briefly that it came from a prototype. Trim to the decision-rich parts, not a working demo, just the important bits.
