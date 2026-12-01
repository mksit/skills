---
name: research
description: Investigate a question against high-trust primary sources and capture the findings as a Markdown file in the repo. Use when the user wants a topic researched, docs or API facts gathered, or reading legwork delegated to a background agent.
---

Spin up a **background agent** to do the research, so you keep working while it reads. Start it with a fresh context window. Dispatch it as the plugin's read-only `explorer` agent. It can't spawn agents of its own, and the only file it writes is its notes file. Never dispatch a general-purpose subagent. If your harness doesn't have the plugin's agents, stop and tell the user to install the plugin. If the repo has a model routing (`.agents/docs/models.md`), dispatch the subagent and pass the model the `research` role names.

Its job:

1. Investigate the question against **primary sources** (official docs, source code, specs, first-party APIs), not a secondary write-up of them. Follow every claim back to the source that owns it.
2. Write the findings to a single Markdown file, citing each claim's source.
3. Save it where the repo already keeps such notes; match the existing convention, and if there is none, put it somewhere sensible and say where.
