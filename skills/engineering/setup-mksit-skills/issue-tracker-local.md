# Issue tracker: Local Markdown

Issues and specs for this repo live as markdown files in `.agents/docs/scratch/`.

## Conventions

- One feature per directory: `.agents/docs/scratch/<feature-slug>/`
- The spec is `.agents/docs/scratch/<feature-slug>/spec.md`
- Implementation issues are one file per ticket at `.agents/docs/scratch/<feature-slug>/issues/<NN>-<slug>.md`, numbered from `01`, never a single combined tickets file
- **List an area's issues, newest first**: `ls -t $(grep -rli '<area terms>' .agents/docs/scratch --include='*.md')` lists the matching specs and tickets, newest first. Read each relevant one.
- Triage state is recorded as a `Status:` line near the top of each issue file (see `triage-labels.md` for the role strings)
- Comments and conversation history append to the bottom of the file under a `## Comments` heading

## What an issue holds

An issue body or comment records the spec, the results and the decisions, each in its current form. The process stays out of it: who proposed what, review back-and-forth, corrections and history. When a decision changes, edit the body or comment that holds it.

## Stage labels

A design plan, its spec and its tickets share one issue file. A `Stage:` line near the top marks its stage: `planned` (`brainstorm` wrote the design plan, with no spec) or `specced` (`to-spec` appended the spec below the plan). A stage is not a triage role.

## When a skill says "publish to the issue tracker"

Create a new file under `.agents/docs/scratch/<feature-slug>/` (creating the directory if needed).

## When a skill says "fetch the relevant ticket"

Read the file at the referenced path. The user will normally pass the path or the issue number directly.

## Wayfinding operations

Used by `/wayfinder`. The **map** is a file with one **child** file per ticket.

- **Map**: `.agents/docs/scratch/<effort>/map.md` (the Notes / Decisions-so-far / Fog body).
- **Child ticket**: `.agents/docs/scratch/<effort>/issues/NN-<slug>.md`, numbered from `01`, with the question in the body. A `Type:` line records the ticket type (`research`/`prototype`/`interview`/`task`); a `Status:` line records `claimed`/`resolved`.
- **Blocking**: a `Blocked by: NN, NN` line near the top. A ticket is unblocked when every file it lists is `resolved`.
- **Frontier**: scan `.agents/docs/scratch/<effort>/issues/` for files that are open, unblocked, and unclaimed; first by number wins.
- **Claim**: set `Status: claimed` and save before any work.
- **Resolve**: append the answer under an `## Answer` heading, set `Status: resolved`, then append a context pointer (gist + link) to the map's Decisions-so-far in `map.md`.
