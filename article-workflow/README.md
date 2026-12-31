# Article workflow

One request runs nine independent writing skills. Instructions are in English. The [sample](sample.md) and [trial report](run.md) are in Persian.

## Run

1. Open the repository root in a file-aware assistant or extract the entire ZIP. Keep all ten skill folders together.
2. Start with [the main skill](SKILL.md). Send one of the requests below with your research materials. A chat without file access needs the main instruction and the nine section instructions attached.
3. Check unresolved questions before using the draft. For a repeatable trial, keep the report out of the input and compare it after the run.

**Draft** — “Follow article-workflow/SKILL.md in draft mode. Use the attached questions, sources, methods and data. Write in Persian and separate unresolved items.”

**Review** — “Follow article-workflow/SKILL.md in review mode. Check my manuscript against the supplied study records. Locate unsupported claims and give minimal corrections.”

**Trial** — “Run article-workflow/sample.md in trace-only mode. Remove F2 from the available evidence, rerun affected steps and show what changed.”

## Section instructions

1. [Literature review](../article-literature-review/SKILL.md)
2. [Introduction](../article-introduction/SKILL.md)
3. [Methodology](../article-methodology/SKILL.md)
4. [Results](../article-results/SKILL.md)
5. [Conclusion](../article-conclusion/SKILL.md)
6. [Appendices](../article-appendices/SKILL.md)
7. [Title](../article-title/SKILL.md)
8. [Abstract](../article-abstract/SKILL.md)
9. [Keywords](../article-keywords/SKILL.md)

Each section folder also contains a standalone exercise in `tests/inputs.md` and an example response in `tests/review.md`. These exercises are separate from the integrated trial.
