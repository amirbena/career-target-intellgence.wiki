# Career Targeting Intelligence Wiki

**Career Targeting Intelligence** turns a candidate's background and goals into a prioritized, evidence-based research map: which roles are really open and a fit, which companies are worth targeting, and which recruiters and hiring managers are worth contacting, in what order. It runs on demand inside your AI assistant. It does not scrape, monitor in the background, or send outreach. The main [README](https://github.com/amirbena/career-target-intellgence/blob/main/README.md) has the full overview and install steps.

This Wiki explains the **Claude Skill** that does the work: what it does, how it is put together, what each reference and template is for, and how to change it safely.

> **This Wiki is explanatory only.** It summarizes and links to files in the [main repository](https://github.com/amirbena/career-target-intellgence), which is the single source of truth for methodology, policies, workflows, schemas, ranking models, and output contracts. If a page here ever disagrees with a repository file, the repository file wins and the page has a bug.

## Where to start

**I want to use the Skill**
1. [[Using the Skill|Using-the-Skill]]: purpose, scope, when it activates, example requests.
2. [[How the Skill Works|How-the-Skill-Works]]: the journeys it runs, in concept.
3. [[Templates]]: what each output looks like.

**I want to understand how it is built**
1. [[Architecture (deep dive)|Architecture]]: what the Skill does and how it works, in depth, with diagrams.
2. [[Skill Anatomy|Skill-Anatomy]]: `SKILL.md`, references, templates, and how they relate to the canonical sources.
3. [[References]]: every reference file and the canonical sources it adapts.
4. [[Templates]]: every output template and its canonical contract.

**I want to contribute**
1. [[Extending the Skill|Extending-the-Skill]]: adding or changing a reference or template, and the validation expected before merge.
2. [[Maintaining the Wiki|Maintaining-the-Wiki]]: who owns what, and the manual update rule for this Wiki.

**I am an AI coding agent working on the repository**
1. Read [AGENTS.md](https://github.com/amirbena/career-target-intellgence/blob/main/AGENTS.md) first; it routes you to the policy that owns your task.
2. Use the [repository map](https://github.com/amirbena/career-target-intellgence/blob/main/docs/repository-map.md) to find the canonical home of any concern.
3. Treat this Wiki as orientation, never as a source of rules.

## Not covered here

The ChatGPT Plugin and the Claude Project are separate surfaces of the same methodology. For them, start at the [repository map](https://github.com/amirbena/career-target-intellgence/blob/main/docs/repository-map.md) and [installation guide](https://github.com/amirbena/career-target-intellgence/blob/main/docs/installation.md).
