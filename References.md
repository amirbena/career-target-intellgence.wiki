# References

*Explanatory page. Canonical source: [`skills/career-targeting-intelligence/references/`](https://github.com/amirbena/career-target-intellgence/tree/main/skills/career-targeting-intelligence/references) and the canonical files each reference names. Source mapping: [`claude/skill-manifest.md`](https://github.com/amirbena/career-target-intellgence/blob/main/claude/skill-manifest.md).*

The Skill has **9 reference files**. Each one adapts canonical methodology for execution in Claude, is loaded only when a request needs it, and names its canonical sources at the top. For the exact rules, fields, and numbers, follow the links; this page only says what each file is for. How they fit together: [[Skill Anatomy|Skill-Anatomy]].

| Reference | Topic | Loads for |
| --- | --- | --- |
| [Candidate Intelligence](#candidate-intelligence) | Candidate Profile and Search Criteria | analyzing a candidate, building criteria |
| [Job Intelligence](#job-intelligence) | Jobs, verification, fit, company state | job discovery and verification, fit, company state |
| [Company Intelligence](#company-intelligence) | Company records, discovery, classification | discovering, classifying, ranking companies |
| [People Intelligence](#people-intelligence) | Recruiters and hiring managers | finding people |
| [Activity Verification](#activity-verification) | A person's recent public activity | only when explicitly requested |
| [Ranking and Exclusions](#ranking-and-exclusions) | Scoring, exclusion, eligibility, priority | fit, ranking, outreach queue |
| [Workflow Routing](#workflow-routing) | Operating modes and module routing | criteria, journeys |
| [Output Generation](#output-generation) | Output contracts and readability | building any output |
| [Quality and Trust](#quality-and-trust) | Evidence, confidence, freshness, quality gates | nearly every request |

## Candidate Intelligence

Defines how a Candidate Profile is built from a resume or background description, and how Search Criteria are built from the profile plus explicit user constraints.
Source: [`candidate-intelligence.md`](https://github.com/amirbena/career-target-intellgence/blob/main/skills/career-targeting-intelligence/references/candidate-intelligence.md). Canonical: [`candidate-profile.schema.md`](https://github.com/amirbena/career-target-intellgence/blob/main/schemas/candidate-profile.schema.md), [`search-criteria.schema.md`](https://github.com/amirbena/career-target-intellgence/blob/main/schemas/search-criteria.schema.md), [`analyze-candidate.md`](https://github.com/amirbena/career-target-intellgence/blob/main/workflows/analyze-candidate.md), [`build-search-criteria.md`](https://github.com/amirbena/career-target-intellgence/blob/main/workflows/build-search-criteria.md).

## Job Intelligence

The primary reference for the Job Search Journey. Covers the Job Record, the Company State Record, current job verification, candidate-job fit, and company-state checks. Eligibility-gate mechanics live in Ranking and Exclusions.
Source: [`job-intelligence.md`](https://github.com/amirbena/career-target-intellgence/blob/main/skills/career-targeting-intelligence/references/job-intelligence.md). Canonical: [`job-record.schema.md`](https://github.com/amirbena/career-target-intellgence/blob/main/schemas/job-record.schema.md), [`company-state-record.schema.md`](https://github.com/amirbena/career-target-intellgence/blob/main/schemas/company-state-record.schema.md), [`job-verification-policy.md`](https://github.com/amirbena/career-target-intellgence/blob/main/core/job-verification-policy.md), [`job-search-journey.md`](https://github.com/amirbena/career-target-intellgence/blob/main/workflows/job-search-journey.md), [`discover-jobs.md`](https://github.com/amirbena/career-target-intellgence/blob/main/workflows/discover-jobs.md), [`verify-job.md`](https://github.com/amirbena/career-target-intellgence/blob/main/workflows/verify-job.md), [`evaluate-candidate-job-fit.md`](https://github.com/amirbena/career-target-intellgence/blob/main/workflows/evaluate-candidate-job-fit.md), [`verify-company-state.md`](https://github.com/amirbena/career-target-intellgence/blob/main/workflows/verify-company-state.md).

## Company Intelligence

Covers the Company Record and the procedures for discovering target companies and classifying and ranking them. Scoring weights are in Ranking and Exclusions, not here.
Source: [`company-intelligence.md`](https://github.com/amirbena/career-target-intellgence/blob/main/skills/career-targeting-intelligence/references/company-intelligence.md). Canonical: [`company-record.schema.md`](https://github.com/amirbena/career-target-intellgence/blob/main/schemas/company-record.schema.md), [`discover-companies.md`](https://github.com/amirbena/career-target-intellgence/blob/main/workflows/discover-companies.md), [`classify-and-rank-companies.md`](https://github.com/amirbena/career-target-intellgence/blob/main/workflows/classify-and-rank-companies.md).

## People Intelligence

Covers the Person Record and the procedure for finding recruiters, technical recruiters, and hiring managers, including checking current employment. Person scoring is in Ranking and Exclusions.
Source: [`people-intelligence.md`](https://github.com/amirbena/career-target-intellgence/blob/main/skills/career-targeting-intelligence/references/people-intelligence.md). Canonical: [`person-record.schema.md`](https://github.com/amirbena/career-target-intellgence/blob/main/schemas/person-record.schema.md), [`discover-people.md`](https://github.com/amirbena/career-target-intellgence/blob/main/workflows/discover-people.md).

## Activity Verification

Covers the Activity Record and verifying a person's recent public hiring activity. It runs only on explicit request, separately from job-status verification; an activity URL alone is weak evidence.
Source: [`activity-verification.md`](https://github.com/amirbena/career-target-intellgence/blob/main/skills/career-targeting-intelligence/references/activity-verification.md). Canonical: [`activity-record.schema.md`](https://github.com/amirbena/career-target-intellgence/blob/main/schemas/activity-record.schema.md), [`verify-activity.md`](https://github.com/amirbena/career-target-intellgence/blob/main/workflows/verify-activity.md).

## Ranking and Exclusions

Holds the scoring weights, bands, thresholds, and sequences: the company and person ranking models, the exclusion policy, the job eligibility gate, and the outreach priority model. These numbers are canonical and are never approximated.
Source: [`ranking-and-exclusions.md`](https://github.com/amirbena/career-target-intellgence/blob/main/skills/career-targeting-intelligence/references/ranking-and-exclusions.md). Canonical: [`company-ranking-model.md`](https://github.com/amirbena/career-target-intellgence/blob/main/ranking/company-ranking-model.md), [`person-ranking-model.md`](https://github.com/amirbena/career-target-intellgence/blob/main/ranking/person-ranking-model.md), [`exclusion-policy.md`](https://github.com/amirbena/career-target-intellgence/blob/main/ranking/exclusion-policy.md), [`job-eligibility-gate.md`](https://github.com/amirbena/career-target-intellgence/blob/main/ranking/job-eligibility-gate.md), [`outreach-priority-model.md`](https://github.com/amirbena/career-target-intellgence/blob/main/ranking/outreach-priority-model.md).

## Workflow Routing

Defines the operating modes and the minimum-required-modules routing logic, plus how a Research State moves between stages. See [[How the Skill Works|How-the-Skill-Works]].
Source: [`workflow-routing.md`](https://github.com/amirbena/career-target-intellgence/blob/main/skills/career-targeting-intelligence/references/workflow-routing.md). Canonical: [`workflow.md`](https://github.com/amirbena/career-target-intellgence/blob/main/core/workflow.md), [`job-search-journey.md`](https://github.com/amirbena/career-target-intellgence/blob/main/workflows/job-search-journey.md), [`full-journey.md`](https://github.com/amirbena/career-target-intellgence/blob/main/workflows/full-journey.md), [`focused-task-routing.md`](https://github.com/amirbena/career-target-intellgence/blob/main/workflows/focused-task-routing.md), [`resume-journey.md`](https://github.com/amirbena/career-target-intellgence/blob/main/workflows/resume-journey.md), [`research-state.schema.md`](https://github.com/amirbena/career-target-intellgence/blob/main/schemas/research-state.schema.md).

## Output Generation

Adapts the output contracts: canonical column sets and ordering, the readability and voice rules, and how to use the matching template. Columns are never added, dropped, renamed, or reordered. See [[Templates]].
Source: [`output-generation.md`](https://github.com/amirbena/career-target-intellgence/blob/main/skills/career-targeting-intelligence/references/output-generation.md). Canonical: [`output-contracts.md`](https://github.com/amirbena/career-target-intellgence/blob/main/core/output-contracts.md), [`csv-column-contracts.md`](https://github.com/amirbena/career-target-intellgence/blob/main/outputs/csv-column-contracts.md), [`readability-guide.md`](https://github.com/amirbena/career-target-intellgence/blob/main/outputs/readability-guide.md), and the [`outputs/`](https://github.com/amirbena/career-target-intellgence/tree/main/outputs) templates.

## Quality and Trust

Adapts the shared source policy, confidence model, freshness policy, and quality gates, including how current job availability and company state are summarized. Evidence states and freshness rules are canonical and are not reworded.
Source: [`quality-and-trust.md`](https://github.com/amirbena/career-target-intellgence/blob/main/skills/career-targeting-intelligence/references/quality-and-trust.md). Canonical: [`source-policy.md`](https://github.com/amirbena/career-target-intellgence/blob/main/core/source-policy.md), [`confidence-model.md`](https://github.com/amirbena/career-target-intellgence/blob/main/core/confidence-model.md), [`freshness-policy.md`](https://github.com/amirbena/career-target-intellgence/blob/main/core/freshness-policy.md), [`quality-gates.md`](https://github.com/amirbena/career-target-intellgence/blob/main/core/quality-gates.md), [`job-verification-policy.md`](https://github.com/amirbena/career-target-intellgence/blob/main/core/job-verification-policy.md).
