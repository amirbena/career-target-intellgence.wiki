# How the Skill Works

*Explanatory page. Canonical source: [`core/workflow.md`](https://github.com/amirbena/career-target-intellgence/blob/main/core/workflow.md), [`workflows/`](https://github.com/amirbena/career-target-intellgence/tree/main/workflows), [`references/workflow-routing.md`](https://github.com/amirbena/career-target-intellgence/blob/main/skills/career-targeting-intelligence/references/workflow-routing.md).*

> This page is the short overview. For the full mechanics (request lifecycle, data model, verification, trust layer, ranking, and state), see [[Architecture]].

## The default: a job-first journey

For "find me jobs" and equivalent requests, the Skill runs the **Job Search Journey**:

Candidate Profile → Search Criteria → Job Discovery → Job Verification → Candidate/Job Fit → Company State → Recruiter and Hiring-Manager Discovery → Outreach Prioritization.

The main result is the **Verified Jobs Map**. A role reaches it only after passing a hard availability and fit gate. A role that fails stays visible in the Unverified and Rejected Job Leads output with a specific reason. Company attractiveness never substitutes for a verified, fitting role. Journey definition: [`workflows/job-search-journey.md`](https://github.com/amirbena/career-target-intellgence/blob/main/workflows/job-search-journey.md).

## Four operating modes

| Mode | Use when | Canonical |
| --- | --- | --- |
| **Job Search Journey** | The user wants open roles (default for job-discovery intent) | [`job-search-journey.md`](https://github.com/amirbena/career-target-intellgence/blob/main/workflows/job-search-journey.md) |
| **Company Targeting Journey** | The user wants a company-first pass, or companies worth targeting without a role open today | [`full-journey.md`](https://github.com/amirbena/career-target-intellgence/blob/main/workflows/full-journey.md) |
| **Focused Task** | The user names one module ("find recruiters at these three companies") | [`focused-task-routing.md`](https://github.com/amirbena/career-target-intellgence/blob/main/workflows/focused-task-routing.md) |
| **Resume Journey** | A Research State is already visible in the conversation | [`resume-journey.md`](https://github.com/amirbena/career-target-intellgence/blob/main/workflows/resume-journey.md) |

The routing rule is minimum required modules: run only what the request and the current context call for, do not repeat approved work, and never silently widen a focused request. Resuming never assumes a Research State that is not actually in the conversation.

## Per-module procedures

Each module has its own procedure in [`workflows/`](https://github.com/amirbena/career-target-intellgence/tree/main/workflows): [analyze a candidate](https://github.com/amirbena/career-target-intellgence/blob/main/workflows/analyze-candidate.md), [build search criteria](https://github.com/amirbena/career-target-intellgence/blob/main/workflows/build-search-criteria.md), [discover jobs](https://github.com/amirbena/career-target-intellgence/blob/main/workflows/discover-jobs.md), [verify a job](https://github.com/amirbena/career-target-intellgence/blob/main/workflows/verify-job.md), [evaluate fit](https://github.com/amirbena/career-target-intellgence/blob/main/workflows/evaluate-candidate-job-fit.md), [verify company state](https://github.com/amirbena/career-target-intellgence/blob/main/workflows/verify-company-state.md), [discover companies](https://github.com/amirbena/career-target-intellgence/blob/main/workflows/discover-companies.md), [classify and rank companies](https://github.com/amirbena/career-target-intellgence/blob/main/workflows/classify-and-rank-companies.md), [discover people](https://github.com/amirbena/career-target-intellgence/blob/main/workflows/discover-people.md), [verify activity](https://github.com/amirbena/career-target-intellgence/blob/main/workflows/verify-activity.md), and [build the outreach queue](https://github.com/amirbena/career-target-intellgence/blob/main/workflows/build-outreach-queue.md).

## Trust rules in concept

- Every public-data claim is evidence-backed, labeled as an inference, or marked unverified. Nothing is invented.
- Evidence carries a confidence state and a freshness window; stale claims are named where they are used.
- Whether a job is open is verified separately and dated. A job post alone does not prove the role is open, and a discovery on a job board is cross-checked against the official careers site first.
- Company-state events (layoffs, freezes) are context; they do not silently change a job's status.
- Activity verification runs only when the user asks for it.

The rules themselves live in [`source-policy.md`](https://github.com/amirbena/career-target-intellgence/blob/main/core/source-policy.md), [`confidence-model.md`](https://github.com/amirbena/career-target-intellgence/blob/main/core/confidence-model.md), [`freshness-policy.md`](https://github.com/amirbena/career-target-intellgence/blob/main/core/freshness-policy.md), [`job-verification-policy.md`](https://github.com/amirbena/career-target-intellgence/blob/main/core/job-verification-policy.md), and [`quality-gates.md`](https://github.com/amirbena/career-target-intellgence/blob/main/core/quality-gates.md).

## Worked example

A synthetic end-to-end journey is in [`examples/tova/`](https://github.com/amirbena/career-target-intellgence/tree/main/examples/tova).
