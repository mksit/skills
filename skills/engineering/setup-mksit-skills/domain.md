# Domain Docs

How the engineering skills should consume this repo's domain documentation when exploring the codebase.

## Before exploring, read these, in this order

1. **The latest issues on the area**: the most recently updated issues, open and closed, that touch the area you're about to work in. List them as the issue tracker's **List recent issues for an area** says, and read each relevant one with its latest comments. They hold the newest decisions and measured results.
2. **`.agents/docs/GLOSSARY.md`**, or **`.agents/docs/GLOSSARY-MAP.md`** if it exists: it points at one `GLOSSARY.md` per context. Read each one relevant to the topic.
3. **`.agents/docs/adr/`**: read ADRs that touch the area you're about to work in. In multi-context repos, also check `src/<context>/.agents/docs/adr/` for context-scoped decisions.

An issue is a lead, not the truth. The code is the final word on what the system does now. If an issue's decision contradicts an ADR, flag it as **Flag ADR conflicts** says; never follow the issue silently.

If any of these files don't exist, or the repo has no issue tracker, **proceed silently**. Don't flag their absence; don't suggest creating them upfront. The `/domain-modeling` skill (reached via `/brainstorm` and `/improve-codebase-architecture`) creates them lazily when terms or decisions actually get resolved.

## File structure

Single-context repo (most repos):

```
/
├── .agents/docs/
│   ├── GLOSSARY.md
│   └── adr/
│       ├── 0001-event-sourced-orders.md
│       └── 0002-postgres-for-write-model.md
└── src/
```

Multi-context repo (presence of `.agents/docs/GLOSSARY-MAP.md`):

```
/
├── .agents/docs/
│   ├── GLOSSARY-MAP.md
│   └── adr/                           ← system-wide decisions
└── src/
    ├── ordering/
    │   └── .agents/docs/
    │       ├── GLOSSARY.md
    │       └── adr/                   ← context-specific decisions
    └── billing/
        └── .agents/docs/
            ├── GLOSSARY.md
            └── adr/
```

## Use the glossary's vocabulary

When your output names a domain concept (in an issue title, a refactor proposal, a hypothesis, a test name), use the term as defined in `GLOSSARY.md`. Don't drift to synonyms the glossary explicitly avoids.

If the concept you need isn't in the glossary yet, that's a signal: either you're inventing language the project doesn't use (reconsider) or there's a real gap (note it for `/domain-modeling`).

## Flag ADR conflicts

If your output contradicts an existing ADR, surface it explicitly rather than silently overriding:

> _Contradicts ADR-0007 (event-sourced orders), but worth reopening because…_
