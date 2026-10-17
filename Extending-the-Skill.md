# Extending the Skill

*Explanatory page. Canonical source: [`AGENTS.md`](https://github.com/amirbena/career-target-intellgence/blob/main/AGENTS.md), [`policies/packaging-rules.md`](https://github.com/amirbena/career-target-intellgence/blob/main/policies/packaging-rules.md), [`policies/git-workflow.md`](https://github.com/amirbena/career-target-intellgence/blob/main/policies/git-workflow.md), [`docs/development.md`](https://github.com/amirbena/career-target-intellgence/blob/main/docs/development.md), [`tests/package-alignment-checklist.md`](https://github.com/amirbena/career-target-intellgence/blob/main/tests/package-alignment-checklist.md). If this page differs from them, they win.*

## First, decide where the change belongs

- **A change to methodology** (a field, rule, threshold, workflow step, or output contract) is made in the canonical directories first: `core/`, `schemas/`, `ranking/`, `workflows/`, or `outputs/`. The Skill then adapts it.
- **A change to how Claude executes** an existing methodology (routing, loading, wording) belongs in `skills/career-targeting-intelligence/`.
- **A user-facing capability** is complete only when it is exposed through all three surfaces (ChatGPT Custom GPT, Claude Skill, Claude Project) with equivalent behavior. Wording may differ; behavior must not. Documentation-only and tooling changes are exempt. See [cross-package delivery](https://github.com/amirbena/career-target-intellgence/blob/main/AGENTS.md#cross-package-delivery).

Never copy a rule into a reference by paraphrase that changes its meaning, and never hand-edit generated output (`chatgpt/knowledge/`, `dist/`).

## Adding a reference

1. Put or update the methodology in its canonical file first.
2. Add the file under [`references/`](https://github.com/amirbena/career-target-intellgence/tree/main/skills/career-targeting-intelligence/references), following the existing pattern: what it adapts, a **Canonical sources** list at the top, and no restated scoring numbers that belong to another reference.
3. Add it to the progressive-loading table in [`SKILL.md`](https://github.com/amirbena/career-target-intellgence/blob/main/skills/career-targeting-intelligence/SKILL.md) so it loads only for the intents that need it.
4. Add it to the file list and source mapping in [`claude/skill-manifest.md`](https://github.com/amirbena/career-target-intellgence/blob/main/claude/skill-manifest.md).
5. Update the other surfaces for equivalence, and the checks in [`tests/package-alignment-checklist.md`](https://github.com/amirbena/career-target-intellgence/blob/main/tests/package-alignment-checklist.md) if they are affected.
6. Update [[References]] in this Wiki (see [[Maintaining the Wiki|Maintaining-the-Wiki]]).

## Adding a template

1. Make sure the canonical output template in [`outputs/`](https://github.com/amirbena/career-target-intellgence/tree/main/outputs) and, for tabular outputs, the column set in [`csv-column-contracts.md`](https://github.com/amirbena/career-target-intellgence/blob/main/outputs/csv-column-contracts.md) exist first. Columns are never added, dropped, renamed, or reordered in the Skill alone.
2. Add the template under [`templates/`](https://github.com/amirbena/career-target-intellgence/tree/main/skills/career-targeting-intelligence/templates), mirroring the canonical placeholder structure and the Summary-first readability pattern.
3. Reference it from [`output-generation.md`](https://github.com/amirbena/career-target-intellgence/blob/main/skills/career-targeting-intelligence/references/output-generation.md) and the manifest.
4. Update the other surfaces for equivalence.
5. Update [[Templates]] in this Wiki.

## Changing the Skill description

The packaged `description` in the `SKILL.md` frontmatter must stay under 2400 characters (prefer 2200 or fewer). The build enforces it. Put detail in the body and references, not the description.

## Validation before merge

Run what applies from [`docs/development.md`](https://github.com/amirbena/career-target-intellgence/blob/main/docs/development.md) and the [package alignment checklist](https://github.com/amirbena/career-target-intellgence/blob/main/tests/package-alignment-checklist.md):

```bash
./scripts/package/package-claude-skill.sh
./scripts/package/package-claude-plugin.sh
./scripts/package/package-claude-external-kit.sh
```

The Skill packager also runs the description length gate. Then confirm the packaged ZIP contains the new file and matches the manifest, verify relative Markdown links, inspect the final diff for only expected files, and commit. Branch naming, PR descriptions, release labels, and merge rules are in [`policies/git-workflow.md`](https://github.com/amirbena/career-target-intellgence/blob/main/policies/git-workflow.md); label meanings are in [`policies/issue-labels.md`](https://github.com/amirbena/career-target-intellgence/blob/main/policies/issue-labels.md).

## Working with an AI coding agent

Agents follow the same rules. Point them at [AGENTS.md](https://github.com/amirbena/career-target-intellgence/blob/main/AGENTS.md); [CLAUDE.md](https://github.com/amirbena/career-target-intellgence/blob/main/CLAUDE.md) adds only Claude-specific guidance.
