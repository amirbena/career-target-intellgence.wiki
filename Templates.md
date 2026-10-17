# Templates

*Explanatory page. Canonical source: [`skills/career-targeting-intelligence/templates/`](https://github.com/amirbena/career-target-intellgence/tree/main/skills/career-targeting-intelligence/templates) and the canonical output contracts in [`outputs/`](https://github.com/amirbena/career-target-intellgence/tree/main/outputs) and [`core/output-contracts.md`](https://github.com/amirbena/career-target-intellgence/blob/main/core/output-contracts.md).*

The Skill has **10 templates**. Each is an empty structure with `{{placeholders}}` that the Skill starts from when it produces an output. Outputs are produced only when requested (or listed in a journey's requested outputs); they are not merged into one oversized table, and a CSV-compatible export is made only after the Markdown output exists. Column sets and ordering are canonical: see [`csv-column-contracts.md`](https://github.com/amirbena/career-target-intellgence/blob/main/outputs/csv-column-contracts.md) and the [Output Generation reference](References#output-generation).

| Template | Output |
| --- | --- |
| [Candidate Profile](#candidate-profile) | Structured background and goals |
| [Search Criteria](#search-criteria) | What to search for and what to avoid |
| [Verified Jobs Map](#verified-jobs-map) | Roles that passed the gate (primary job-search output) |
| [Unverified Job Leads](#unverified-and-rejected-job-leads) | Leads that did not pass, with reasons |
| [Company Map](#target-company-map) | Ranked target companies |
| [Excluded Companies](#excluded-companies) | Companies excluded, with reasons |
| [People Map](#people-map) | Relevant recruiters and managers |
| [Activity Verification](#activity-verification-report) | Evidence of recent public activity |
| [Outreach Queue](#outreach-priority-queue) | Recommended manual next actions |
| [Research State](#research-state) | Progress record for resuming a journey |

## Candidate Profile

The starting output of most journeys: the candidate's background, strengths, and goals in a fixed structure, with a status and last-updated date. Input: a resume or background description. Produced by the [Candidate Intelligence reference](References#candidate-intelligence).
Source: [`candidate-profile.md`](https://github.com/amirbena/career-target-intellgence/blob/main/skills/career-targeting-intelligence/templates/candidate-profile.md). Canonical: [`candidate-profile-template.md`](https://github.com/amirbena/career-target-intellgence/blob/main/outputs/candidate-profile-template.md), [`candidate-profile.schema.md`](https://github.com/amirbena/career-target-intellgence/blob/main/schemas/candidate-profile.schema.md).

## Search Criteria

The explicit targets and constraints a search runs against, with status and last-updated date. Input: the Candidate Profile plus user constraints.
Source: [`search-criteria.md`](https://github.com/amirbena/career-target-intellgence/blob/main/skills/career-targeting-intelligence/templates/search-criteria.md). Canonical: [`search-criteria-template.md`](https://github.com/amirbena/career-target-intellgence/blob/main/outputs/search-criteria-template.md), [`search-criteria.schema.md`](https://github.com/amirbena/career-target-intellgence/blob/main/schemas/search-criteria.schema.md).

## Verified Jobs Map

The primary output for job-search intent: only roles that passed the availability and candidate hard-constraint gate, with evidence, confidence, and check dates. Input: verified Job Records and the fit evaluation. Carries a mandatory disclaimer.
Source: [`verified-jobs-map.md`](https://github.com/amirbena/career-target-intellgence/blob/main/skills/career-targeting-intelligence/templates/verified-jobs-map.md). Canonical: [`verified-jobs-map-template.md`](https://github.com/amirbena/career-target-intellgence/blob/main/outputs/verified-jobs-map-template.md), [`job-eligibility-gate.md`](https://github.com/amirbena/career-target-intellgence/blob/main/ranking/job-eligibility-gate.md).

## Unverified and Rejected Job Leads

Leads that did not pass verification or the gate, kept visible with a specific reason instead of being silently dropped. Input: Job Records that failed or are unverified.
Source: [`unverified-job-leads.md`](https://github.com/amirbena/career-target-intellgence/blob/main/skills/career-targeting-intelligence/templates/unverified-job-leads.md). Canonical: [`unverified-job-leads-template.md`](https://github.com/amirbena/career-target-intellgence/blob/main/outputs/unverified-job-leads-template.md).

## Target Company Map

The ranked set of target companies from the Company Targeting Journey, with classification and priority. Input: classified and ranked Company Records.
Source: [`company-map.md`](https://github.com/amirbena/career-target-intellgence/blob/main/skills/career-targeting-intelligence/templates/company-map.md). Canonical: [`company-map-template.md`](https://github.com/amirbena/career-target-intellgence/blob/main/outputs/company-map-template.md), [`company-ranking-model.md`](https://github.com/amirbena/career-target-intellgence/blob/main/ranking/company-ranking-model.md).

## Excluded Companies

Companies removed from consideration and why, so exclusions stay auditable. Input: companies hit by the exclusion policy.
Source: [`excluded-companies.md`](https://github.com/amirbena/career-target-intellgence/blob/main/skills/career-targeting-intelligence/templates/excluded-companies.md). Canonical: [`excluded-companies-template.md`](https://github.com/amirbena/career-target-intellgence/blob/main/outputs/excluded-companies-template.md), [`exclusion-policy.md`](https://github.com/amirbena/career-target-intellgence/blob/main/ranking/exclusion-policy.md).

## People Map

The relevant recruiters, technical recruiters, and hiring managers at target companies or verified roles, ordered by the person ranking model. Input: Person Records.
Source: [`people-map.md`](https://github.com/amirbena/career-target-intellgence/blob/main/skills/career-targeting-intelligence/templates/people-map.md). Canonical: [`people-map-template.md`](https://github.com/amirbena/career-target-intellgence/blob/main/outputs/people-map-template.md), [`person-ranking-model.md`](https://github.com/amirbena/career-target-intellgence/blob/main/ranking/person-ranking-model.md).

## Activity Verification Report

Evidence about a person's recent public hiring activity. Produced only when activity verification was explicitly requested. Input: Activity Records.
Source: [`activity-verification.md`](https://github.com/amirbena/career-target-intellgence/blob/main/skills/career-targeting-intelligence/templates/activity-verification.md). Canonical: [`activity-verification-template.md`](https://github.com/amirbena/career-target-intellgence/blob/main/outputs/activity-verification-template.md), [`activity-record.schema.md`](https://github.com/amirbena/career-target-intellgence/blob/main/schemas/activity-record.schema.md).

## Outreach Priority Queue

Recommended **manual** next actions in priority order, optionally tied to a specific verified job. The Skill never sends outreach. Input: ranked companies and people.
Source: [`outreach-queue.md`](https://github.com/amirbena/career-target-intellgence/blob/main/skills/career-targeting-intelligence/templates/outreach-queue.md). Canonical: [`outreach-queue-template.md`](https://github.com/amirbena/career-target-intellgence/blob/main/outputs/outreach-queue-template.md), [`outreach-priority-model.md`](https://github.com/amirbena/career-target-intellgence/blob/main/ranking/outreach-priority-model.md).

## Research State

Not a research result but the progress record: stage statuses, journey mode, and identity, used to resume a journey from context. It exists only if it is present in the conversation. Input: the journey's current progress.
Source: [`research-state.md`](https://github.com/amirbena/career-target-intellgence/blob/main/skills/career-targeting-intelligence/templates/research-state.md). Canonical: [`research-state.schema.md`](https://github.com/amirbena/career-target-intellgence/blob/main/schemas/research-state.schema.md), [`workflow.md`](https://github.com/amirbena/career-target-intellgence/blob/main/core/workflow.md).
