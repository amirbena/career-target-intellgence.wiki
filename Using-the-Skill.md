# Using the Skill

*Explanatory page. Canonical source: [`SKILL.md`](https://github.com/amirbena/career-target-intellgence/blob/main/skills/career-targeting-intelligence/SKILL.md), [`claude/skill-trigger-policy.md`](https://github.com/amirbena/career-target-intellgence/blob/main/claude/skill-trigger-policy.md), [`core/scope-and-non-goals.md`](https://github.com/amirbena/career-target-intellgence/blob/main/core/scope-and-non-goals.md).*

## What it is for

The Skill helps a job seeker research targets instead of guessing. It analyzes a candidate's background, finds currently open roles and verifies they are still open, checks the state of the companies behind them, finds relevant recruiters and hiring managers, and produces an evidence-based **manual** outreach queue. Every time-sensitive claim carries a source and a check date, and rejected leads stay visible with a reason.

## What it will and will not do

It handles analysis, criteria, job and company discovery and verification, fit evaluation, ranking, people discovery, optional activity verification, and outreach prioritization. It does not remember across chats, monitor anything in the background, scrape private content, send messages or connection requests, or change your files unless you ask in the moment. The full list is under "Explicit non-actions" in [`SKILL.md`](https://github.com/amirbena/career-target-intellgence/blob/main/skills/career-targeting-intelligence/SKILL.md) and in [scope and non-goals](https://github.com/amirbena/career-target-intellgence/blob/main/core/scope-and-non-goals.md).

## When it activates

The trigger policy sorts requests into three kinds:

- **Methodology required:** the request needs new evidence, scoring, or a new record (analyze a candidate, discover or verify jobs, rank companies, find recruiters, build an outreach queue). The Skill runs only the modules the request needs.
- **Partial reference:** the request is about existing results (explain a score, reformat an output, summarize an approved output, refresh one stale claim). It may consult a reference but does not re-run research.
- **Not required:** unrelated to career targeting.

Details and edge cases: [`claude/skill-trigger-policy.md`](https://github.com/amirbena/career-target-intellgence/blob/main/claude/skill-trigger-policy.md).

## Example requests

- *Here is my resume. Build my Candidate Profile.*
- *Find currently open Senior Backend roles that match my experience.*
- *Find relevant recruiters for this verified open role: [job URL].*
- *Why is this company Priority 2?*

A focused request like the last one runs only what it needs; it does not widen into a full journey. See [[How the Skill Works|How-the-Skill-Works]].

## Installing

Install steps for Claude Code, Claude Desktop, Codex, Cursor, and others, including their verification status, live in the [installation guide](https://github.com/amirbena/career-target-intellgence/blob/main/docs/installation.md). They are not repeated here.

## Reading the outputs

Each output has a fixed shape. See [[Templates]] for what each one is and when it is produced.
