---
name: article-workflow
description: "Draft or audit a research paper in one request. Route verified inputs through nine section skills, reconcile claims and update affected sections when evidence changes."
---

# Article workflow

Use the manuscript language unless asked otherwise. Run all nine linked skills in order. Read each SKILL.md when needed, apply its workflow and acceptance check, and pass only relevant fields onward. Never treat practice files as evidence. If a skill is unavailable, identify it and mark that step pending.

## One request

Accept free text or the [sample format](sample.md). Extract once and reuse.

- **Mode** — draft or review. Review requires the manuscript with section or paragraph labels. Record language and journal limits if supplied.
- **Q** — numbered questions, population, setting, measures and intended comparisons.
- **S** — sources with author, year, identifier, relevant passage or table and access limits. Distinguish background literature from the study being reported.
- **M** — design, recruitment, eligibility, exclusions, measurement, procedure and analysis per question.
- **D** — data or authoritative outputs, analysis IDs, units, denominators, uncertainty and supporting files. Separate these from draft claims.

Ask once for missing essentials, naming the affected claim. For example, “Which model output gives the adjusted coefficient, covariates and fitted sample for Q2?” Proceed with independent work. Mark unavailable claims pending. Never invent numbers, citations, approvals or file contents.

## Execution order

| Step and skill | Input | Output → destination |
|---|---|---|
| 1 [Literature review](../article-literature-review/SKILL.md) | Q, S | Comparison and scoped gap → introduction and literature section |
| 2 [Introduction](../article-introduction/SKILL.md) | Q, gap, M scope | Rationale and explicit questions → opening and methods check |
| 3 [Methodology](../article-methodology/SKILL.md) | Q, M, data definitions | Procedure and question-to-analysis map → methods and results |
| 4 [Results](../article-results/SKILL.md) | Map, D, displays | Verified findings by question → results, conclusion and abstract |
| 5 [Conclusion](../article-conclusion/SKILL.md) | Q, findings, design limits | Bounded answer and implications → closing and abstract |
| 6 [Appendices](../article-appendices/SKILL.md) | Body references and files | Matched inventory or reason for omission → callouts and end matter |
| 7 [Title](../article-title/SKILL.md) | Q, scope, design, supported answer | Preferred title → heading. Keep alternative and rationale in notes |
| 8 [Abstract](../article-abstract/SKILL.md) | Purpose, methods, verified results, conclusion | Checked summary → front matter |
| 9 [Keywords](../article-keywords/SKILL.md) | Title, abstract, measures and design | Ranked distinct terms → indexing line |

## Consistency pass

Track each claim as Q → M → finding ID → source location → uses. Check population, units, denominator, direction, estimate type, adjustment and uncertainty. A source can verify transcription without allowing recalculation. For example, pass F2 from the final model to Results and then to the abstract as standardized β, never as Pearson r.

Compare title and abstract against the checked body. Reject causal language for an association. Resolve conflicts at the earliest affected step using the primary output. Invalidate downstream uses, rerun their skills and recheck the chain. Stop when all claims match or only unresolved questions remain. If a result disappears, retain its question and documented procedure, flag the missing answer and withhold final approval. Missing does not mean null.

## Deliver

**Draft** — assemble title, abstract, keywords, introduction, literature review, methods, results, conclusion, cited sources and applicable appendices. Remove repeated background, keep terms consistent and separate working notes from prose. Return a partial draft if blocked. In trace-only mode return the [run log](run.md) format instead.

**Review** — apply the same nine checks to existing passages. For each section return pass, revise, pending or inapplicable with location, criterion, evidence and smallest correction. Distinguish a missing source from a contradicted claim. Recheck revised passages and report remaining blockers. Preserve unaffected prose.

[Execution guide](README.md)
