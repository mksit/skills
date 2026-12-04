# Third-party notices

## advisor

`agents/advisor.md` is adapted from `agents/fable-advisor.md` in https://github.com/DannyMac180/fable-advisor, used under the MIT License:

```
MIT License

Copyright (c) 2026 Dan McAteer

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## Elephant-Goldfish Model

The lens critique and the cold reader in `skills/engineering/brainstorm/` (`SKILL.md` and `LENSES.md`) follow the Goldfish reviews of the Elephant-Goldfish Model, https://github.com/google/elephant-goldfish-model, licensed under the Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). The idea is taken from its `egm-brainstorm` skill, its brainstorm design (`docs/designs/brainstorm.md`) and its `zoom_out` and `inventive_catalyst` personas. The readiness read in `skills/engineering/to-tickets/SKILL.md` follows its `implementation_readiness` persona. No text is copied: the lenses, briefs and output format are written for this repo, and the lens set is cut to fit it.

## pstack

`skills/engineering/brainstorm/RED-FLAGS.md` and `skills/engineering/brainstorm/DESIGN-PLAN.md` are adapted from `skills/architect/references/design-red-flags.md` and `skills/architect/references/rationale-template.md` in pstack, used under the MIT License. So are the skills in `skills/principles/`, adapted from the `principle-*` skills of the same name in pstack, with these changes:

- Each drops `user-invocable: false` from its frontmatter, so it is model-invoked like the repo's other skills.
- `principle-explain-the-number` drops its pointer to pstack's `benchmark-checklist` skill, `principle-prove-it-works` its mention of `show-me-your-work` and its section on how often a check runs (the repo's own `principle-check-the-blast-radius` replaces it), and `principle-type-system-discipline` its mention of `typescript-best-practices`: the repo has none of them.

`agents/explorer.md` quotes the state-to-hold axis of pstack's `principle-minimize-reader-load`, and `skills/engineering/implement-spec/SKILL.md` quotes the **Why** of its `principle-never-block-on-the-human`.


```
MIT License

Copyright (c) 2026 Lauren Tan
Copyright (c) 2026 Michael Denyer

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
