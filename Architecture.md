# Architecture: how the Skill works, in depth

*Explanatory page. Canonical source: the references under [`skills/career-targeting-intelligence/references/`](https://github.com/amirbena/career-target-intellgence/tree/main/skills/career-targeting-intelligence/references) and the files they adapt in [`core/`](https://github.com/amirbena/career-target-intellgence/tree/main/core), [`schemas/`](https://github.com/amirbena/career-target-intellgence/tree/main/schemas), [`ranking/`](https://github.com/amirbena/career-target-intellgence/tree/main/ranking), [`workflows/`](https://github.com/amirbena/career-target-intellgence/tree/main/workflows), and [`outputs/`](https://github.com/amirbena/career-target-intellgence/tree/main/outputs). This page explains the mechanisms; exact fields, scoring numbers, thresholds, and column sets are deliberately **not** repeated here. Follow the links for them.*

**On this page:** [Design principles](#design-principles) · [System context](#1-system-context) · [Request lifecycle](#2-request-lifecycle) · [Data model](#3-the-data-model) · [Job Search Journey](#4-the-job-search-journey) · [Verifying a job](#5-verifying-a-job-the-heart-of-the-skill) · [Trust layer](#6-the-trust-layer) · [Company Targeting](#7-company-targeting-classification-exclusion-ranking) · [People and activity](#8-people-and-activity) · [Outreach queue](#9-the-outreach-priority-queue) · [Research State](#10-state-and-resuming) · [Guardrails](#11-guardrails) · [Worked example](#12-worked-example) · [Read next](#where-to-read-next)

## What the Skill does

It takes a candidate's background and goals and produces a **prioritized, evidence-backed research map**: which roles are genuinely open and a fit, which companies deserve attention, which recruiters and hiring managers are worth contacting, and in what order. Everything it says about the outside world carries a source, a confidence state, and a check date. It recommends next steps; the user takes them.

## Design principles

Six ideas explain almost every rule in the Skill.

| Principle | What it means in practice |
| --- | --- |
| **Evidence over assertion** | A claim is sourced, labeled as an inference, or marked unverified. Nothing is invented, and "I could not verify this" is a valid, visible result. |
| **Gates before scores** | A role must pass hard availability and fit gates. Scores rank only things that already qualify; a high score never rescues a role that fails a gate. |
| **Keep different questions separate** | Suitability is not hiring. A person's employment is not a job's availability. A company event is not a role's status. Each is its own claim with its own evidence. |
| **Rejections stay visible** | Failed leads, excluded companies, and unverifiable people are reported with a reason, never silently dropped. |
| **Minimum required work** | Only the modules a request needs run, references load on demand, and approved work is not repeated. |
| **Manual only** | No background monitoring, scraping, scheduling, or sending. The Skill recommends; the human acts. |

## 1. System context

The methodology lives in the main repository. Each platform adapts it; none redefines it. Distribution packages are built from the adapted sources.

```mermaid
flowchart TB
    subgraph CANON["Canonical sources: single source of truth"]
        direction LR
        CORE["core/<br/>workflow, trust policies,<br/>quality gates, contracts"]
        SCH["schemas/<br/>record shapes"]
        RANK["ranking/<br/>scoring, exclusion,<br/>eligibility, priority"]
        WF["workflows/<br/>journeys, modules"]
        OUT["outputs/<br/>templates, CSV columns"]
    end
    subgraph SURF["Behavioral surfaces: adapt, never redefine"]
        direction LR
        GPT["ChatGPT<br/>Custom GPT"]
        SKILL["Claude Skill<br/>(this page)"]
        PROJ["Claude Project"]
    end
    subgraph DIST["Distribution: built by scripts"]
        direction LR
        GPTP["ChatGPT Plugin"]
        SKZIP["Skill ZIP"]
        CPLUG["Claude Plugin"]
        KIT["External install kit"]
    end
    CANON --> GPT
    CANON --> SKILL
    CANON --> PROJ
    GPT --> GPTP
    SKILL --> SKZIP
    SKILL --> CPLUG
    SKZIP --> KIT
    PROJ --> KIT
```

A capability is complete only when all three surfaces expose it with equivalent behavior. Wording may differ; behavior may not. See [[Skill Anatomy|Skill-Anatomy]] and [cross-package delivery](https://github.com/amirbena/career-target-intellgence/blob/main/AGENTS.md#cross-package-delivery).

## 2. Request lifecycle

What happens between a user message and an output.

```mermaid
flowchart TB
    REQ(["User request"]) --> TRIG{"Trigger policy"}
    TRIG -- "unrelated to career targeting" --> NONE["No Skill involvement"]
    TRIG -- "about existing results<br/>(explain, reformat, summarize)" --> PART["Consult one reference.<br/>Do not re-run research."]
    TRIG -- "needs new evidence,<br/>scoring, or records" --> MODE{"Pick operating mode"}

    MODE --> JSJ["Job Search Journey<br/>default for job intent"]
    MODE --> CTJ["Company Targeting Journey"]
    MODE --> FOC["Focused Task<br/>one module"]
    MODE --> RES["Resume Journey<br/>from a Research State"]

    JSJ --> PLAN["Routing: minimum required modules,<br/>reuse context, skip approved work"]
    CTJ --> PLAN
    FOC --> PLAN
    RES --> PLAN

    PLAN --> LOAD["Load references on demand<br/>(stage by stage in a journey)"]
    LOAD --> RUN["Run modules, build records"]
    RUN --> QG{"Quality gate<br/>for this output type"}
    QG -- "fails" --> FIX["Repair, downgrade, or<br/>mark unverified"]
    FIX --> QG
    QG -- "passes" --> TPL["Fill the output template"]
    PART --> TPL
    TPL --> OUTP(["Output: sources, confidence,<br/>check dates, rejections visible"])
```

Three details matter:

- **Routing is minimal and explicit.** "Check whether these roles are still open" runs verification only. "Why is this Priority 2?" explains the existing ranking without re-running anything. "Change commute to 20 minutes" updates the criteria and refreshes only what depends on commute. Nothing silently widens into a full journey. Illustrative routing table: [`workflow-routing.md`](https://github.com/amirbena/career-target-intellgence/blob/main/skills/career-targeting-intelligence/references/workflow-routing.md).
- **Context is used, not assumed.** The Skill uses what is in the conversation (messages, an uploaded resume, a visible Research State). A later user correction beats anything inferred. It never claims access to other chats or storage. A non-blocking gap becomes a labeled assumption; only a genuinely blocking gap becomes a question.
- **Progressive loading** keeps each request small: `SKILL.md` maps intent to one or two references, for example "verify a specific job" loads Job Intelligence, and "build an outreach queue" loads Ranking and Exclusions plus Output Generation. See [[References]].

## 3. The data model

Everything the Skill produces is built from typed **records**, each with required fields, evidence, a `checked_at` date, and a lifecycle status. Records reference one another instead of nesting.

```mermaid
flowchart LR
    CP["Candidate Profile<br/>who the candidate is"] --> SC["Search Criteria<br/>what to look for"]
    SC --> CO["Company Record<br/>identity, type, tech evidence,<br/>hiring evidence"]
    SC --> JR["Job Record<br/>one discovered role,<br/>availability, fit gate"]
    CO --- CS["Company State Record<br/>layoffs, freezes, funding:<br/>time-sensitive events"]
    JR --- CS
    CO --> PR["Person Record<br/>recruiter or hiring manager"]
    JR --> PR
    PR --- AR["Activity Record<br/>public post evidence, A0 to A4"]
    AR -. "never proves a role is open" .-> JR
    RS["Research State<br/>stage statuses, resume point"] -. "tracks progress of all of the above" .-> CP
```

Design choices worth knowing:

- A **Job Record is first-class**, not a note inside a company or activity record, because "is this role open and a fit" is the central question.
- **Company State is a separate record** from the company's stable identity and from any job's status. Time-sensitive events are context that sits beside a role; they never rewrite it.
- **Activity is separate from job availability.** A matching job post found in someone's activity does not prove the role is still open.
- **Scores are not stored on records.** The ranking models compute them, so a score can be explained and recomputed.

Record shapes: [`schemas/`](https://github.com/amirbena/career-target-intellgence/tree/main/schemas), overview in [`core/data-model.md`](https://github.com/amirbena/career-target-intellgence/blob/main/core/data-model.md).

## 4. The Job Search Journey

The default for "find me jobs". Each stage has one job, and each hands records to the next.

```mermaid
flowchart TB
    S1["1. Candidate Profile<br/>extract, classify tech as primary,<br/>secondary, or familiar, confirm with user"] --> S2["2. Search Criteria<br/>roles, seniority, stack strictness,<br/>commute, company types"]
    S2 --> S3["3. Job Discovery<br/>wide net: careers pages, boards,<br/>recruiter posts. Identity only."]
    S3 --> S4["4. Job Verification<br/>official-site cross-check, dated"]
    S4 --> GA{"Gate A<br/>availability"}
    GA -- "open or likely open" --> GB{"Gate B<br/>candidate fit"}
    GA -- "fails" --> REJ
    GB -- "passes" --> S5["5. Company State<br/>context for each surviving role"]
    GB -- "hard constraint violated" --> REJ
    S5 --> S6["6. People discovery<br/>recruiters and managers"]
    S6 --> S7["7. Outreach prioritization<br/>manual next actions"]
    S5 -. "primary output" .-> VJM(["Verified Jobs Map"])
    REJ(["Unverified and Rejected<br/>Job Leads, each with a reason"])
```

Notes by stage:

1. **Candidate Profile.** Built from a resume or description. Provenance is tracked per field (user-confirmed, inferred, or assumed), technologies are never upgraded beyond the evidence, leadership is never inferred without direct evidence, and the draft goes back to the user for approval. An approved profile is reused, not rebuilt.
2. **Search Criteria.** Built from the profile plus explicit constraints. User constraints override inferred ones; the commute limit is always configurable per search; "product companies only" must come from an explicit user statement. Changing criteria invalidates only what the change affects.
3. **Discovery** is deliberately broad and fills identity and source only. It claims nothing about availability or fit yet.
4. **Verification** is covered in the next section.
5. **Gates.** Gate A asks whether the role is currently open. Gate B checks role family, seniority, mandatory technologies, exclusions, geography, work model, and user must-haves. **Unknown evidence is never treated as a pass or a fail.** Failing either gate makes the role a Rejected Lead with a specific reason. Company attractiveness cannot substitute for passing a gate.
6. **Company State** is attached to roles that passed, as disclosed context, never merged into availability or fit.

Canonical: [`workflows/job-search-journey.md`](https://github.com/amirbena/career-target-intellgence/blob/main/workflows/job-search-journey.md), [`ranking/job-eligibility-gate.md`](https://github.com/amirbena/career-target-intellgence/blob/main/ranking/job-eligibility-gate.md).

## 5. Verifying a job: the heart of the Skill

The principle: **none of these alone proves a role is open** (a LinkedIn page, a Glassdoor or Indeed listing, a recruiter post, a search snippet, or a company simply being attractive). Those can *discover* a role; only the company's own sources can *verify* it. The Skill prefers a few strongly verified matches over many stale or unverifiable ones.

```mermaid
flowchart TB
    D["Role discovered<br/>(any source)"] --> SRC{"Found on an official<br/>careers site or company-controlled ATS?"}
    SRC -- "yes, and current" --> VO["Verified Open"]
    SRC -- "official evidence exists<br/>but is not conclusive" --> LO["Likely Open / Partially Verified<br/>shown in a separate, lower-confidence section"]
    SRC -- "discovered via a third party:<br/>attempt the official cross-check" --> X{"Official site<br/>accessible?"}
    X -- "no" --> UV["Unable to Verify"]
    X -- "yes, role not there" --> NF["Not Found on Official Site<br/>(not the same as Closed)"]
    X -- "yes, explicitly closed or expired" --> CL["Closed<br/>needs exact date and evidence"]
    VO --> GATE["Passes Gate A"]
    LO --> GATE
    UV --> LEAD["Rejected Lead<br/>stays visible"]
    NF --> LEAD
    CL --> LEAD
```

Rules that follow from this:

- The cross-check attempt and its outcome are **always recorded**, even when it fails.
- **Absence from a careers search is not proof of closure**; it means the check failed or the listing may be stale. That is why "Not Found on Official Site" is its own status.
- A search snippet is never itself a verification outcome.
- `job_status` is stamped with an exact `checked_at` date. Old job posts default to *unknown*, not *open*.
- A closed role, or one violating a hard constraint, can never be a Primary Candidate.

Canonical: [`core/job-verification-policy.md`](https://github.com/amirbena/career-target-intellgence/blob/main/core/job-verification-policy.md), [`workflows/verify-job.md`](https://github.com/amirbena/career-target-intellgence/blob/main/workflows/verify-job.md).

## 6. The trust layer

Every claim passes through the same three mechanisms, defined once and applied by every module.

```mermaid
flowchart LR
    CLAIM["A claim about<br/>the outside world"] --> SRC["Source tier<br/>ten categories, official first,<br/>snippet and unverifiable last"]
    SRC --> ST["Evidence state<br/>one of six"]
    ST --> FR["Freshness check<br/>exact dates by claim type"]
    FR --> USE{"May it support<br/>a recommendation?"}
    USE -- "Verified" --> YES["Yes, stated directly"]
    USE -- "Supported Inference" --> INF["Yes, with the inference disclosed"]
    USE -- "Unverified, Unable to Verify,<br/>Contradicted, Stale" --> NO["Caveat, historical context,<br/>or missing information only"]
```

- **Source policy.** Prefer official sources. A snippet needs corroboration. One job posting is not evidence of a company-wide stack; one profile is not evidence of a team-wide stack; an old title is not evidence of current employment; conflicting sources stay visible instead of being silently resolved; inaccessible content is never marked verified.
- **Six evidence states:** Verified, Supported Inference, Unverified, Unable to Verify, Contradicted, Stale. Confidence is **per claim**, not per record, so one record can hold claims at several levels. Wording is constrained: a single posting never becomes "the company uses X".
- **Freshness.** Each claim type has its own expectation (company identity changes slowly; job availability needs current verification; public activity must fall inside an exact lookback window). A stale field makes only that field stale. Refreshes touch only the affected research, and only after an explicit request; no rule implies monitoring.
- **Quality gates** run per output type before anything is returned, plus a universal final check that every public-data claim is sourced, labeled as inference, or marked unverified.

Canonical: [`source-policy.md`](https://github.com/amirbena/career-target-intellgence/blob/main/core/source-policy.md), [`confidence-model.md`](https://github.com/amirbena/career-target-intellgence/blob/main/core/confidence-model.md), [`freshness-policy.md`](https://github.com/amirbena/career-target-intellgence/blob/main/core/freshness-policy.md), [`quality-gates.md`](https://github.com/amirbena/career-target-intellgence/blob/main/core/quality-gates.md). Skill form: [Quality and Trust](References#quality-and-trust).

## 7. Company targeting: classification, exclusion, ranking

The Company Targeting Journey is company-first and is used when the user wants companies worth targeting, even without a verified opening today. A company shown without a verified role must say so; it never implies an opening.

```mermaid
flowchart LR
    DISC["Discover<br/>broad, unclassified,<br/>Draft records"] --> CLS["Classify<br/>company type with evidence,<br/>never from marketing alone"]
    CLS --> EXC{"Exclusion policy"}
    EXC -- "Included" --> RANK["Rank<br/>8 weighted dimensions,<br/>shared 5-band rubric"]
    EXC -- "Needs Review<br/>(e.g. unclear type)" --> PROV["Provisional score,<br/>labeled provisional"]
    EXC -- "Excluded" --> EXR["Separate exclusion report,<br/>reason required"]
    RANK --> TIER["Priority tier"]
    PROV --> TIER
    TIER --> SEL["Company Selection<br/>user confirms who carries forward"]
    SEL --> NEXT["People discovery"]
```

- **Classify before rank.** Company-type filtering happens *before* scoring, not as a low score. An unclear type goes to Needs Review rather than being auto-excluded.
- **Exclusion is not a zero score.** A zero-scoring included company stays on the map; an excluded one leaves the map and is reported separately, so exclusions stay auditable. A changed criterion can un-exclude a company.
- **A score is an explanation, not a truth claim.** Every dimension uses the same five bands (full, strong, moderate, low, none), and missing evidence caps a dimension at "no supported fit" rather than penalizing beyond zero. The current-hiring signal is deliberately a small dimension and can never compensate for poor fit elsewhere.
- **Re-scoring is targeted.** When one input changes, only the affected dimensions are recomputed; a material change keeps the prior score in the notes, and an approved ranking moves back to Draft before it is overwritten, so approved results are never silently replaced.
- **Company Selection is a human checkpoint,** not a re-scoring step.

Canonical: [`company-ranking-model.md`](https://github.com/amirbena/career-target-intellgence/blob/main/ranking/company-ranking-model.md), [`exclusion-policy.md`](https://github.com/amirbena/career-target-intellgence/blob/main/ranking/exclusion-policy.md), [`workflows/full-journey.md`](https://github.com/amirbena/career-target-intellgence/blob/main/workflows/full-journey.md).

## 8. People and activity

Finding the right person is its own evidence problem. Two ideas keep it honest.

**Roles are classified by evidence, not title.** Recruiter-family roles count mainly through recruiting relevance; manager-family roles through managerial and team relevance; HR business partners sit in between and do not inherit full relevance without specific evidence. A matching title at the wrong team is not a match. Current employment is verified before someone counts as an active contact, a former employee is generally dropped from active outreach, name ambiguity is preserved rather than guessed away, and profile URLs are never fabricated. The Skill never says a manager "will manage" the candidate, only that they "may manage a relevant team".

**Activity is a ladder, and it only runs on request.**

```mermaid
flowchart LR
    A0["A0<br/>Profile only"] --> A1["A1<br/>Activity page only"]
    A1 --> A2["A2<br/>Specific dated post"]
    A2 --> A3["A3<br/>Hiring-related post"]
    A3 --> A4["A4<br/>Matching job post"]
```

A profile URL alone is A0 and an activity-page URL alone is A1, so neither proves recent activity. A2 and above need a specific dated post. A3 needs clearly hiring-related content. A4 needs a post that genuinely matches the target role. Authored posts are kept distinct from reposts, lookback windows use exact dates, and even A4 **does not prove the role is open**, which must be verified separately through the job path. Person scoring uses the activity level, so weak activity evidence cannot earn a strong score.

Canonical: [`person-ranking-model.md`](https://github.com/amirbena/career-target-intellgence/blob/main/ranking/person-ranking-model.md), [`workflows/discover-people.md`](https://github.com/amirbena/career-target-intellgence/blob/main/workflows/discover-people.md), [`workflows/verify-activity.md`](https://github.com/amirbena/career-target-intellgence/blob/main/workflows/verify-activity.md).

## 9. The Outreach Priority Queue

The last stage turns ranked companies, people, and verified roles into **recommended manual actions**.

- The queue is an **ordered ladder** of recommendation types, strongest first: a relevant hiring manager or recruiter attached to a qualifying verified Job Record ranks highest, then people with a matching A4 post but no verified role, then A3 hiring activity, then direct application to a verified role, then lower-evidence options down to "do more research" and "skip".
- Actions come from a **fixed list**: Apply Now, Connect, Send Direct Message, Follow Activity, Verify Role, Research Team, Revisit Later, Skip. Nothing outside it is recommended.
- **"Apply Now" requires a Job Record** that is current and Verified Open. An A4 post with no qualifying Job Record downgrades the recommendation to *Verify Role*.
- **Evidence boundaries cap the action.** Stale activity can only lead to follow, research, or revisit; unresolved employment caps the action at *Research Team* or lower.
- When evidence is otherwise equal, a relevant hiring manager outranks a recruiter, with defined exceptions and a deterministic tie-break sequence ending in alphabetical order so results are reproducible.
- When a verified Job Record exists, its id is associated with the entry. This is descriptive only. **The Skill never sends, connects, or schedules anything.**

Canonical: [`outreach-priority-model.md`](https://github.com/amirbena/career-target-intellgence/blob/main/ranking/outreach-priority-model.md), [`workflows/build-outreach-queue.md`](https://github.com/amirbena/career-target-intellgence/blob/main/workflows/build-outreach-queue.md).

## 10. State and resuming

The Skill has **no memory across chats**. Continuity comes from a **Research State** that lives in the conversation: a record of stage statuses that lets a journey resume where it stopped.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> NotStarted
    NotStarted --> Draft
    Draft --> Completed
    Completed --> Approved
    Completed --> Stale: evidence ages
    Approved --> Stale: evidence ages
    Stale --> Draft: refresh
    Completed --> Superseded: replaced
    Approved --> Superseded: replaced
    NotStarted --> NotRequested: not asked for
    note right of NotRequested
        Common for activity verification.
        Not a gap to fill.
    end note
```

*Simplified from the seven-value status enum; the schema is authoritative.*

Resuming follows a few rules:

- **Reuse** `Completed` and `Approved` stages; **finish** `Draft` ones; **refresh** `Stale` ones; keep `Superseded` ones traceable instead of deleting them.
- **Refresh only what is stale.** Stale public research does not force rebuilding an approved profile or criteria. Updated criteria invalidate only what they affect.
- If no Research State is visible, the Skill says so and starts fresh. It never fabricates prior progress.
- Export (CSV-compatible) is optional, user-initiated, and made only from an output that already exists in Markdown.

Canonical: [`schemas/research-state.schema.md`](https://github.com/amirbena/career-target-intellgence/blob/main/schemas/research-state.schema.md), [`workflows/resume-journey.md`](https://github.com/amirbena/career-target-intellgence/blob/main/workflows/resume-journey.md).

## 11. Guardrails

What the Skill refuses to do, and the reason behind each.

| It will not | Because |
| --- | --- |
| Remember across chats, monitor, schedule, or recheck in the background | It cannot honestly claim state or continuous coverage it does not have |
| Scrape private content or bypass access controls | Only public, accessible evidence supports claims |
| Send messages or connection requests, or change your files unprompted | Outreach and edits are the user's decisions |
| Invent companies, people, URLs, activity, or postings | Unsourced claims would poison every downstream step |
| Treat a job post, activity URL, or snippet as proof of an open role | Existence is not availability |
| Let a layoff or funding event auto-close or auto-open a role | Company events are context, not job status |
| Let a company's appeal stand in for a role passing the gates | Attractiveness is not eligibility |

The authoritative list is under "Explicit non-actions" in [`SKILL.md`](https://github.com/amirbena/career-target-intellgence/blob/main/skills/career-targeting-intelligence/SKILL.md) and in [scope and non-goals](https://github.com/amirbena/career-target-intellgence/blob/main/core/scope-and-non-goals.md).

## 12. Worked example

A synthetic request, "Find me currently open Senior Backend roles", end to end.

1. **Trigger and mode.** New research with job intent, so the Job Search Journey runs. Job Intelligence and Quality and Trust are loaded first.
2. **Context.** An approved Candidate Profile is already in the conversation, so it is reused; Search Criteria are built from it and the user's commute limit.
3. **Discovery.** Five roles are found: three on a job board, one via a recruiter post, one on an official careers page.
4. **Verification.**
   - The role on the official page is current, so it is **Verified Open**.
   - Of the board-discovered roles, one is confirmed on the company's own careers page (**Verified Open**), one is not on the accessible official site (**Not Found on Official Site**), and one's company site is unreachable (**Unable to Verify**).
   - The recruiter-post role has partial official evidence, so it is **Likely Open** and goes in the separate lower-confidence section.
5. **Gates.** One of the three roles that passed Gate A requires a mandatory technology the candidate lacks, a hard-constraint failure, so it becomes a Rejected Lead (hard technology mismatch). Two roles pass both gates.
6. **Company State.** A recent layoff report is found for one employer. It is shown beside that role as dated, labeled context and does not change the role's status.
7. **People and queue.** Recruiters for the two passing roles are found and their employment checked. The queue puts a verified recruiter attached to a Verified Open role first, with the recommended action *Apply Now*. A manager whose employment could not be confirmed is capped at *Research Team*.
8. **Output.** The user receives the **Verified Jobs Map** (with the lower-confidence section visibly separate) and the **Unverified and Rejected Job Leads** report showing every lead that fell out and why. Nothing is sent.

A complete, fully synthetic run with real outputs is in [`examples/tova/`](https://github.com/amirbena/career-target-intellgence/tree/main/examples/tova).

## Where to read next

| To go deeper on | Read |
| --- | --- |
| What each reference holds and which sources it adapts | [[References]] |
| Each output's shape | [[Templates]] |
| The file layout and packaging | [[Skill Anatomy|Skill-Anatomy]] |
| A shorter overview of the journeys | [[How the Skill Works|How-the-Skill-Works]] |
| Changing any of this safely | [[Extending the Skill|Extending-the-Skill]] |
| The repository-level architecture document | [`docs/architecture.md`](https://github.com/amirbena/career-target-intellgence/blob/main/docs/architecture.md) |
