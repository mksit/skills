---
"mksit-skills": minor
---

The `advisor` now gives a second opinion on every decision an orchestrator takes and every result it cannot explain, not only on open choices the orchestrator has no recommendation for. `principle-work-autonomously` forms a recommendation first, then sends it to the `advisor`, whose verdict settles the choice; a failed check or a number that disagrees with an earlier one goes to the `advisor` with the caller's reading of the cause; simple obstacles (build errors, lint, a wrong argument, a job out of memory) are fixed in the same round with no second opinion, and choices that arrive together share one dispatch. `implement-spec` sends each implementer report's decisions and open items to the `advisor` before it acts on them, and its closing report pairs every decision with the verdict. The `advisor` agent gains the **Second opinion** occasion.
