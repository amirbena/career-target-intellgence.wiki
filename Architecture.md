# Architecture

*Explanatory page. Canonical source: [`docs/architecture.md`](https://github.com/amirbena/career-target-intellgence/blob/main/docs/architecture.md), [`docs/repository-map.md`](https://github.com/amirbena/career-target-intellgence/blob/main/docs/repository-map.md), [`AGENTS.md`](https://github.com/amirbena/career-target-intellgence/blob/main/AGENTS.md#cross-package-delivery), [`policies/packaging-rules.md`](https://github.com/amirbena/career-target-intellgence/blob/main/policies/packaging-rules.md). The diagrams are simplified pictures; those files define the details.*

## 1. The big picture: one methodology, three surfaces

The product is a platform-independent **methodology** kept in the main repository. Each platform adapts it; none redefines it. Distribution packages are built from the adapted sources and are not behavioral surfaces of their own.

```mermaid
flowchart TB
    subgraph CANON["Canonical sources: the single source of truth"]
        direction LR
        CORE["core/<br/>scope, workflow, trust policies,<br/>quality gates, output contracts"]
        SCH["schemas/<br/>record shapes"]
        RANK["ranking/<br/>scoring, exclusion,<br/>eligibility gate, priority"]
        WF["workflows/<br/>journeys and modules"]
        OUT["outputs/<br/>templates, CSV columns"]
    end

    subgraph SURF["Behavioral surfaces: adapt, never redefine"]
        direction LR
        GPT["ChatGPT Custom GPT<br/>chatgpt/"]
        SKILL["Claude Skill<br/>skills/career-targeting-intelligence/"]
        PROJ["Claude Project<br/>claude/"]
    end

    subgraph DIST["Distribution: built by scripts, never hand-edited"]
        direction LR
        GPTP["ChatGPT Plugin"]
        SKZIP["Skill ZIP"]
        CPLUG["Claude Plugin<br/>and marketplace"]
        KIT["Claude external<br/>install kit"]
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

- A user-facing capability is complete only when all three surfaces expose it with **equivalent behavior**. Wording and presentation may differ; behavior may not. Documentation, tooling, and behavior-neutral refactors are exempt.
- Generated files (`chatgpt/knowledge/`, `dist/`) are never edited by hand. Fix the canonical source and rebuild.

See also [[Skill Anatomy|Skill-Anatomy]] and [[Extending the Skill|Extending-the-Skill]].

## 2. Inside the Claude Skill: how a request is handled

The Skill loads only what a request needs. `SKILL.md` routes; references hold the methodology; templates give outputs their shape; shared trust rules apply to everything.

```mermaid
flowchart LR
    REQ(["User request"]) --> TRIG{"Trigger policy:<br/>new research, existing results,<br/>or unrelated?"}
    TRIG -- unrelated --> NONE["No Skill involvement"]
    TRIG -- "existing results" --> PART["Consult one reference,<br/>do not re-run research"]
    TRIG -- "new research" --> ROUTE["SKILL.md routing:<br/>minimum required modules"]

    ROUTE --> REFS["Load references on demand<br/>(1 to 2 per request,<br/>stage by stage in a journey)"]
    REFS --> RUN["Run the modules:<br/>discover, verify, fit, rank, find people"]
    TRUST["Quality and Trust reference:<br/>sources, confidence, freshness,<br/>quality gates"] -. applies to .-> RUN
    RUN --> TPL["Start from a template"]
    PART --> TPL
    TPL --> RESULT(["Evidence-backed output<br/>with sources and check dates"])
    RESULT -. "manual next steps only" .-> USER(["User acts.<br/>The Skill sends nothing."])
```

The references and templates are described one by one on [[References]] and [[Templates]].

## 3. The default journey: from background to outreach queue

For "find me jobs", the Skill runs the Job Search Journey. A role must pass a hard gate to reach the Verified Jobs Map; anything that fails stays visible with a reason.

```mermaid
flowchart TB
    A["Candidate Profile"] --> B["Search Criteria"]
    B --> C["Job Discovery<br/>careers sites, job boards, recruiter posts"]
    C --> D["Job Verification<br/>official site or ATS cross-check, dated"]
    D --> E{"Eligibility gate:<br/>currently open and<br/>candidate hard constraints met?"}
    E -- yes --> F["Verified Jobs Map<br/>primary output"]
    E -- "no or unverified" --> G["Unverified and Rejected<br/>Job Leads, with reasons"]
    F --> H["Company State<br/>layoffs, freezes, funding:<br/>context, never auto-closes a role"]
    H --> I["Recruiter and hiring-manager discovery"]
    I --> J["Outreach Priority Queue<br/>manual next actions"]
    I -. "only if requested" .-> K["Activity Verification"]
```

Other modes reuse parts of this chain: the **Company Targeting Journey** is company-first, a **Focused Task** enters one module directly, and a **Resume Journey** continues from a Research State that is visible in the conversation. How they differ: [[How the Skill Works|How-the-Skill-Works]].

## Where the details live

| Topic | Canonical home |
| --- | --- |
| Records and fields | [`schemas/`](https://github.com/amirbena/career-target-intellgence/tree/main/schemas), [`core/data-model.md`](https://github.com/amirbena/career-target-intellgence/blob/main/core/data-model.md) |
| Trust and verification | [`core/source-policy.md`](https://github.com/amirbena/career-target-intellgence/blob/main/core/source-policy.md), [`confidence-model.md`](https://github.com/amirbena/career-target-intellgence/blob/main/core/confidence-model.md), [`freshness-policy.md`](https://github.com/amirbena/career-target-intellgence/blob/main/core/freshness-policy.md), [`job-verification-policy.md`](https://github.com/amirbena/career-target-intellgence/blob/main/core/job-verification-policy.md) |
| Ranking and the eligibility gate | [`ranking/`](https://github.com/amirbena/career-target-intellgence/tree/main/ranking) |
| Journeys and routing | [`core/workflow.md`](https://github.com/amirbena/career-target-intellgence/blob/main/core/workflow.md), [`workflows/`](https://github.com/amirbena/career-target-intellgence/tree/main/workflows) |
| Output contracts | [`core/output-contracts.md`](https://github.com/amirbena/career-target-intellgence/blob/main/core/output-contracts.md), [`outputs/`](https://github.com/amirbena/career-target-intellgence/tree/main/outputs) |
| A complete worked example | [`examples/tova/`](https://github.com/amirbena/career-target-intellgence/tree/main/examples/tova) |
