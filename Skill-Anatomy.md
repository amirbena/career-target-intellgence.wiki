# Skill Anatomy

*Explanatory page. Canonical source: [`skills/career-targeting-intelligence/`](https://github.com/amirbena/career-target-intellgence/tree/main/skills/career-targeting-intelligence), [`claude/skill-manifest.md`](https://github.com/amirbena/career-target-intellgence/blob/main/claude/skill-manifest.md), [`docs/repository-map.md`](https://github.com/amirbena/career-target-intellgence/blob/main/docs/repository-map.md), [`policies/packaging-rules.md`](https://github.com/amirbena/career-target-intellgence/blob/main/policies/packaging-rules.md).*

## Three parts

| Part | Role | Page |
| --- | --- | --- |
| [`SKILL.md`](https://github.com/amirbena/career-target-intellgence/blob/main/skills/career-targeting-intelligence/SKILL.md) | The orchestrator: trigger description, in-scope requests, operating modes, the routing rule, which references to load for which intent, and the explicit non-actions | [[Using the Skill|Using-the-Skill]], [[How the Skill Works|How-the-Skill-Works]] |
| [`references/`](https://github.com/amirbena/career-target-intellgence/tree/main/skills/career-targeting-intelligence/references) (9 files) | Methodology the Skill loads on demand: record fields, evidence rules, scoring, and routing, each adapted from canonical sources | [[References]] |
| [`templates/`](https://github.com/amirbena/career-target-intellgence/tree/main/skills/career-targeting-intelligence/templates) (10 files) | Empty output structures the Skill starts from when it produces an output | [[Templates]] |

## Progressive loading

The Skill does not load every reference for every request. `SKILL.md` maps each user intent to the one or two references it needs, and a full journey loads them stage by stage. This keeps context small and behavior predictable.

## Adapted, not redefined

The methodology lives in the main repository's `core/`, `schemas/`, `ranking/`, `workflows/`, and `outputs/` directories. The references adapt it for execution in Claude, and each one names its canonical sources at the top. Where a reference states a rule, number, threshold, or enum, it was copied from the canonical source and must not drift from it. Change the canonical source first, then the reference.

## One of three surfaces

The same methodology is exposed through three behavioral surfaces: the ChatGPT Custom GPT, the Claude Skill, and the Claude Project. They may differ in wording and presentation, not in behavior. The Claude plugin and the external install kit are distribution packages built from the existing Claude sources, not separate surfaces. The rules are in [AGENTS.md](https://github.com/amirbena/career-target-intellgence/blob/main/AGENTS.md#cross-package-delivery) and [`policies/packaging-rules.md`](https://github.com/amirbena/career-target-intellgence/blob/main/policies/packaging-rules.md).

## Packaging

The Skill ZIP is built from `SKILL.md`, `references/`, and `templates/` by an explicit allowlist, and nothing else enters the package (not `core/`, not `examples/`). Generated output is never edited by hand. See [`claude/skill-manifest.md`](https://github.com/amirbena/career-target-intellgence/blob/main/claude/skill-manifest.md) and [`claude/packaging.md`](https://github.com/amirbena/career-target-intellgence/blob/main/claude/packaging.md).
