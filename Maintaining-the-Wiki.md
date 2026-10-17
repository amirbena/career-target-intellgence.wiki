# Maintaining the Wiki

*Explanatory page. Canonical source for every rule mentioned here: the [main repository](https://github.com/amirbena/career-target-intellgence).*

## Authority

The main repository is canonical. This Wiki explains and links; it defines no behavior, rule, threshold, or enum. If a page and a repository file disagree, the repository file is correct and the page is fixed. Never change a canonical file to match the Wiki.

Pages summarize in a few sentences and link to the file that owns the detail. Do not paste policy text, field lists, scoring numbers, or templates into a page.

## Where each concern lives

| Concern | Canonical home |
| --- | --- |
| Product definition, scope, non-goals | [`core/product-definition.md`](https://github.com/amirbena/career-target-intellgence/blob/main/core/product-definition.md), [`core/scope-and-non-goals.md`](https://github.com/amirbena/career-target-intellgence/blob/main/core/scope-and-non-goals.md) |
| Workflow and journeys | [`core/workflow.md`](https://github.com/amirbena/career-target-intellgence/blob/main/core/workflow.md), [`workflows/`](https://github.com/amirbena/career-target-intellgence/tree/main/workflows) |
| Record shapes | [`schemas/`](https://github.com/amirbena/career-target-intellgence/tree/main/schemas) |
| Scoring, exclusion, eligibility, priority | [`ranking/`](https://github.com/amirbena/career-target-intellgence/tree/main/ranking) |
| Output shapes and CSV columns | [`outputs/`](https://github.com/amirbena/career-target-intellgence/tree/main/outputs), [`core/output-contracts.md`](https://github.com/amirbena/career-target-intellgence/blob/main/core/output-contracts.md) |
| Evidence, confidence, freshness, quality gates | [`core/`](https://github.com/amirbena/career-target-intellgence/tree/main/core) |
| The Claude Skill (behavior) | [`skills/career-targeting-intelligence/`](https://github.com/amirbena/career-target-intellgence/tree/main/skills/career-targeting-intelligence) |
| Skill trigger, state, artifact policy | [`claude/`](https://github.com/amirbena/career-target-intellgence/tree/main/claude) |
| Packaging rules and scripts | [`policies/packaging-rules.md`](https://github.com/amirbena/career-target-intellgence/blob/main/policies/packaging-rules.md), [`scripts/`](https://github.com/amirbena/career-target-intellgence/tree/main/scripts) |
| Git, PR, release rules | [`policies/git-workflow.md`](https://github.com/amirbena/career-target-intellgence/blob/main/policies/git-workflow.md) |
| Agent and contributor rules | [`AGENTS.md`](https://github.com/amirbena/career-target-intellgence/blob/main/AGENTS.md) |
| Where everything is | [`docs/repository-map.md`](https://github.com/amirbena/career-target-intellgence/blob/main/docs/repository-map.md) |

## Page conventions

- Page names are hyphenated (`Skill-Anatomy`); internal links use `[[Display text|Page-Name]]`.
- Every page opens with an italic line stating it is explanatory and naming its canonical source.
- Links into the main repository are absolute (`https://github.com/amirbena/career-target-intellgence/blob/main/...`), because relative repository links do not resolve inside a Wiki. Use `/blob/main/` for files and `/tree/main/` for directories.
- User guidance (using, how it works) stays separate from contributor guidance (extending, maintaining). Navigation is the sidebar; add any new page to it.
- Keep the Wiki small. Reference and template detail stays grouped on [[References]] and [[Templates]]; add a page only when a topic no existing page can hold.

## Manual update rule

The Wiki is updated by hand, with no automation. After a change in the main repository that does any of the following, update the affected Wiki pages:

- adds, removes, or renames a file under `skills/career-targeting-intelligence/references/` or `templates/` (update [[References]] or [[Templates]], including the canonical source links);
- changes a reference's or template's purpose, inputs, or outputs;
- changes the trigger policy, operating modes, or journeys the Wiki summarizes, or the surfaces, packages, or journey order shown on [[Architecture]];
- moves or renames a canonical file the Wiki links to.

Order: merge the main-repository change first, then edit the Wiki. Mention the main-repository PR in the Wiki edit message. If the Wiki update has to wait, note it as a follow-up in the main PR description so it is not lost.

Edit through the web editor or by cloning `career-target-intellgence.wiki.git`. Editing is limited to repository collaborators.

## Checking the Wiki

When updating, do a quick manual check:

- every file in `references/` (9) and `templates/` (10) still has its own section with a working source link;
- links into the main repository resolve;
- the sidebar lists every page.

## If drift becomes a problem

Do not add tooling pre-emptively. If a real change shows pages drifting despite the rule above, raise it in a main-repository Issue and decide then.
