---
"mksit-skills": minor
---

`to-tickets` is merged into `to-spec`. `/to-spec` now writes the spec as a comment on the design plan's issue, breaks it into tracer-bullet tickets with blocking edges, has the `advisor` review the breakdown, asks the user to approve it, runs the readiness read, and publishes the tickets as sub-issues. The spec never had a decision of its own for the user, so the two steps were one hand-off too many; the spec stays as the document `code-review` and the final gate check against. `/to-tickets` is gone, and its docs page is archived. The main flow is `brainstorm → to-spec → implement-spec`.
