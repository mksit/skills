---
name: setup-mksit-skills
description: "Configure this repo for the engineering skills: set up its issue tracker, triage label vocabulary, domain doc layout, and subagent model routing. Run once before first use of the other engineering skills."
disable-model-invocation: true
---

# Setup mksit Skills

Scaffold the per-repo configuration that the engineering skills assume:

- **Issue tracker**: where issues live (GitHub by default; local markdown is also supported out of the box)
- **Triage labels**: the strings used for the five canonical triage roles
- **Domain docs**: where `GLOSSARY.md` and ADRs live, and the consumer rules for reading them
- **Model routing**: which subagent, model and effort each role runs on, and which subagent each ticket's tier goes to

This is a prompt-driven skill, not a deterministic script. Explore, present what you found, confirm with the user, then write.

## Process

### 1. Explore

Look at the current repo to understand its starting state. Read whatever exists; don't assume:

- `git remote -v` and `.git/config`: is this a GitHub repo? Which one?
- `AGENTS.md` and `CLAUDE.md` at the repo root: does either exist? Is there already an `## Agent skills` section in either?
- `.agents/docs/GLOSSARY.md` and `.agents/docs/GLOSSARY-MAP.md`. Also look for the legacy names at the repo root (`GLOSSARY.md` / `GLOSSARY-MAP.md` / `CONTEXT.md` / `CONTEXT-MAP.md`) and any per-context `src/<context>/GLOSSARY.md`. If you find a legacy file, offer to `git mv` it to its `GLOSSARY` name under the matching `.agents/docs/`, and rewrite the map's links.
- `.agents/docs/adr/` and any `src/*/.agents/docs/adr/` directories. If you find a legacy `docs/adr/` or `src/*/docs/adr/`, offer to `git mv` it into place.
- `.agents/docs/`: does this skill's prior output already exist? In particular, is there a `.agents/docs/models.md`, and has the user edited it away from the seed?
- The legacy `docs/agents/`: if it holds this skill's earlier output, offer to `git mv` each file into `.agents/docs/`, and rewrite the paths in the `## Agent skills` block.
- `.gitignore`: does a rule ignore `.agents/`? This skill's files need to be committed. If `git check-ignore` reports any of them as ignored, propose negation rules that keep `.agents/docs/` tracked.
- `.agents/docs/scratch/`, or the legacy `.scratch/`: a sign that a local-markdown issue tracker convention is already in use. If you find a legacy `.scratch/`, offer to `git mv` it to `.agents/docs/scratch/`.
- Is the `triage` skill installed? (a `triage` skill folder alongside this one, or `triage` in your available skills.) This decides whether Section B runs at all.
- Monorepo signals: a `pnpm-workspace.yaml`, a `workspaces` field in `package.json`, or a populated `packages/*` with its own `src/`. These are present only in a genuinely large multi-package repo; their absence means single-context, which is almost every repo.

### 2. Present findings and ask

Summarise what's present and what's missing. Then take the sections in order. One section, one answer, then the next.

Lead each section with the recommended answer so the user can accept it in a word. Give a one-line explainer only when the choice genuinely branches; skip the section entirely when exploration already settled it (Section B when `triage` isn't installed, Section C when there's no monorepo).

**Section A: Issue tracker.**

> Explainer: The "issue tracker" is where issues live for this repo. Skills like `to-spec` and `triage` read from and write to it. They need to know whether to call `gh issue create`, write a markdown file under `.agents/docs/scratch/`, or follow some other workflow you describe. Pick the place you actually track work for this repo.

Default posture: these skills were designed for GitHub. If a `git remote` points at GitHub, propose that. If a `git remote` points at GitLab (`gitlab.com` or a self-hosted host), propose GitLab. Otherwise (or if the user prefers), offer:

- **GitHub**: issues live in the repo's GitHub Issues (uses the `gh` CLI)
- **GitLab**: issues live in the repo's GitLab Issues (uses the [`glab`](https://gitlab.com/gitlab-org/cli) CLI)
- **Local markdown**: issues live as files under `.agents/docs/scratch/<feature>/` in this repo (good for solo projects or repos without a remote)
- **Other** (Jira, Linear, etc.): ask the user to describe the workflow in one paragraph; the skill will record it as freeform prose

Record the choice in `.agents/docs/issue-tracker.md`. The GitHub and GitLab templates carry a "PRs as a request surface" flag, defaulted **off**. Leave it off and don't raise it: a user who wants external PRs in the triage queue can flip the flag in the file later.

A GitHub or GitLab tracker needs a reachable repo. When the user picks one and no `git remote` points at that host, get the repo URL from them and wire it up (`git init` if needed, `git remote add origin <url>`) before going further. Done when `gh repo view` / `glab repo view` prints the project from inside this directory; if it can't, stop and tell the user what's missing.

**Section B: Triage label vocabulary.** Skip this section entirely if the `triage` skill isn't installed (exploration told you), since an uninstalled skill needs no labels.

If it is installed, ask exactly one question:

> Do you want to keep the default triage labels? (recommended: **yes**)

The defaults are the five canonical roles, each label string equal to its name: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. On **yes**, write them as-is. Only if the user says no, usually because their tracker already uses other names (e.g. `bug:triage` for `needs-triage`), collect the overrides so `triage` applies existing labels instead of creating duplicates.

**Section C: Domain docs.** Default to **single-context** (one `.agents/docs/GLOSSARY.md` + `.agents/docs/adr/`). This fits almost every repo; write it without asking.

Offer **multi-context** (`.agents/docs/GLOSSARY-MAP.md` pointing to per-context `src/<context>/.agents/docs/GLOSSARY.md` files) only when exploration found monorepo signals. Then confirm which layout they want.

**Section D: Model routing.** Write the seed [models.md](./models.md) without asking. It routes each fixed role (exploration, merger, the reviewers, the `advisor`) to a subagent with a model and effort. It routes each ticket by its tier to a subagent: `fast-worker` for trivial, `implementer` on `opus` for standard and hard, and `advisor` for judgment, which never implements. If `.agents/docs/models.md` already exists, leave it as it is. Never overwrite a user's routing with the seed.

### 3. Confirm and edit

Show the user a draft of:

- The `## Agent skills` block to add to whichever of `CLAUDE.md` / `AGENTS.md` is being edited (see step 4 for selection rules)
- The contents of `.agents/docs/issue-tracker.md`, `.agents/docs/domain.md`, `.agents/docs/models.md`, and `.agents/docs/triage-labels.md` (the last only when `triage` is installed)

Let them edit before writing.

### 4. Write

**Pick the file to edit:**

- If `CLAUDE.md` exists, edit it.
- Else if `AGENTS.md` exists, edit it.
- If neither exists, ask the user which one to create; don't pick for them.

Never create `AGENTS.md` when `CLAUDE.md` already exists (or vice versa); always edit the one that's already there.

If an `## Agent skills` block already exists in the chosen file, update its contents in-place rather than appending a duplicate. Don't overwrite user edits to the surrounding sections.

The block:

```markdown
## Agent skills

### Issue tracker

[one-line summary of where issues are tracked]. See `.agents/docs/issue-tracker.md`.

### Triage labels

[one-line summary of the label vocabulary]. See `.agents/docs/triage-labels.md`.

### Domain docs

[one-line summary of layout: "single-context" or "multi-context"]. See `.agents/docs/domain.md`.

### Model routing

[one-line summary, e.g. "Seed routing: each role and ticket tier to a subagent and model"]. See `.agents/docs/models.md`.

Dispatch every subagent as one of the plugin's agents (`explorer`, `implementer`, `fast-worker`, `advisor`), with the model and effort its role names. Never dispatch a general-purpose subagent.
```

Include the `### Triage labels` sub-block, and write `.agents/docs/triage-labels.md`, only when `triage` is installed and Section B ran. When it isn't, both are omitted.

On GitHub or GitLab, create each label the tracker lacks (`gh label create` / `glab label create`): the stage labels `planned` and `specced` (see the tracker template's **Stage labels**) always, and the configured triage labels when Section B ran.

Then write the docs files using the seed templates in this skill folder as a starting point:

- [issue-tracker-github.md](./issue-tracker-github.md): GitHub issue tracker
- [issue-tracker-gitlab.md](./issue-tracker-gitlab.md): GitLab issue tracker
- [issue-tracker-local.md](./issue-tracker-local.md): local-markdown issue tracker
- [triage-labels.md](./triage-labels.md): label mapping (only if `triage` is installed)
- [domain.md](./domain.md): domain doc consumer rules + layout
- [models.md](./models.md): subagent model routing (skip this if `.agents/docs/models.md` already exists)

For "other" issue trackers, write `.agents/docs/issue-tracker.md` from scratch using the user's description, and copy the **What an issue holds** section from the GitHub template into it.

### 5. Done

Tell the user the setup is complete and which engineering skills will now read from these files. Mention they can edit `.agents/docs/*.md` directly later (including retuning `models.md`); re-running this skill is only necessary if they want to switch issue trackers or restart from scratch.
