# Aurora platform charter

**Status:** Locked

This charter defines why the Aurora platform exists.

## Vision

> Help marketing teams go from "we have an idea" to "we know it worked" — faster, and with proof.

## Goals

### G1 — Build faster

Don't start from scratch. Discover existing models, customer segments, business
rules and past experiments. Reuse what is relevant and quickly turn marketing
ideas into ready-to-build designs.

```mermaid
flowchart LR
    A(["New marketing<br/>idea"])

    subgraph Assets["Existing intelligence"]
        direction TB
        B1["Models"]
        B2["Customer segments"]
        B3["Business rules"]
        B4["Past experiments"]
    end

    A --> C["Discover and reuse"]
    Assets --> C
    C --> D["Ready-to-build<br/>design"]

    classDef input fill:#F1F5F9,stroke:#94A3B8,color:#334155
    classDef asset fill:#EFF6FF,stroke:#93C5FD,color:#1E40AF
    classDef process fill:#DBEAFE,stroke:#3B82F6,color:#1E40AF,stroke-width:2px
    classDef outcome fill:#DCFCE7,stroke:#16A34A,color:#166534,stroke-width:2px

    class A input
    class B1,B2,B3,B4 asset
    class C process
    class D outcome
    style Assets fill:#F8FAFC,stroke:#CBD5E1,stroke-dasharray:5 5

```

### G2 — Decide faster

Turn customer behavior into timely marketing decisions — not days later in a
batch report. Help marketing teams determine what action to take, when to take
it and under what conditions.

```mermaid
flowchart LR
    A["Customer<br/>behavior"] --> B["Customer signal"]

    B --> C["Traditional approach"]
    C --> D["Batch report"]
    D --> E["Delayed decision"]

    B --> F["Marketing intelligence"]
    F --> G["Timely decision"]

    G --> H1["What action?"]
    G --> H2["When?"]
    G --> H3["Under what conditions?"]

    classDef input fill:#F1F5F9,stroke:#94A3B8,color:#334155
    classDef traditional fill:#FEF2F2,stroke:#FCA5A5,color:#991B1B
    classDef intelligence fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:2px
    classDef outcome fill:#DCFCE7,stroke:#16A34A,color:#166534,stroke-width:2px

    class A,B input
    class C,D,E traditional
    class F,G intelligence
    class H1,H2,H3 outcome
    linkStyle 1,2,3 stroke:#EF4444,stroke-width:1.5px,stroke-dasharray:5 5
    linkStyle 4,5,6,7,8 stroke:#9333EA,stroke-width:2px

```

### G3 — Prove it worked

Define what success looks like before launching a campaign or model. Measure
actual results against agreed success metrics and baselines. Use experiments
wherever possible to understand what made the difference.

```mermaid
flowchart LR
    subgraph Before["Before launch"]
        direction TB
        A["Success metrics"]
        B["Baseline"]
        C["Experiment design<br/>where feasible"]
    end

    Before --> D(["Launch"])
    D --> E["Actual results"]

    Before --> F["Evaluate"]
    E --> F

    F --> G["What improved?"]
    F --> H["By how much?"]
    F --> I["What made<br/>the difference?"]

    classDef plan fill:#EFF6FF,stroke:#93C5FD,color:#1E40AF
    classDef launch fill:#F1F5F9,stroke:#94A3B8,color:#334155
    classDef evaluate fill:#DCFCE7,stroke:#16A34A,color:#166534,stroke-width:2px
    classDef evidence fill:#F0FDF4,stroke:#86EFAC,color:#166534

    class A,B,C plan
    class D,E launch
    class F evaluate
    class G,H,I evidence
    style Before fill:#F8FAFC,stroke:#CBD5E1,stroke-dasharray:5 5

```

### G4 — Learn from results

Capture real performance so the next idea starts smarter. Reuse what worked,
improve what underperformed and retire what no longer delivers value.

```mermaid
flowchart LR
    A["Actual<br/>performance"] --> B{"Evaluate<br/>effectiveness"}

    B -->|Performing well| C["Reuse"]
    B -->|Underperforming| D["Improve"]
    B -->|No longer valuable| E["Retire"]

    C --> F["Reusable intelligence"]
    D --> G["Improved intelligence"]
    E --> H["Historical learnings"]

    F --> I["Next marketing idea"]
    G --> I
    H --> I

    classDef input fill:#F1F5F9,stroke:#94A3B8,color:#334155
    classDef review fill:#FFF4E5,stroke:#EA8C00,color:#92400E,stroke-width:2px
    classDef reuse fill:#DCFCE7,stroke:#16A34A,color:#166534
    classDef improve fill:#FEF3C7,stroke:#D97706,color:#92400E
    classDef retire fill:#FEE2E2,stroke:#EF4444,color:#991B1B
    classDef outcome fill:#DBEAFE,stroke:#2563EB,color:#1E40AF,stroke-width:2px

    class A,F,G,H input
    class B review
    class C reuse
    class D improve
    class E retire
    class I outcome

```

## How the goals collectively deliver value

```mermaid
block-beta
    columns 3

    space G1["G1 · SPEED TO BUILD<br/><b>Build faster</b><br/>Reuse and design"] space

    G4["G4 · LEARNING<br/><b>Learn from results</b><br/>Improve and reuse"] CENTER(("Continuous<br/>Marketing<br/>Intelligence<br/>Lifecycle")) G2["G2 · TIMELINESS<br/><b>Decide faster</b><br/>Signals to action"]

    space G3["G3 · EVIDENCE<br/><b>Prove it worked</b><br/>Measure and validate"] space

    G1 --> G2
    G2 --> G3
    G3 --> G4
    G4 --> G1

    classDef build fill:#E8F0FE,stroke:#4285F4,color:#174EA6,stroke-width:2px,rx:12,ry:12
    classDef decide fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:2px,rx:12,ry:12
    classDef prove fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:2px,rx:12,ry:12
    classDef learn fill:#FFF4E5,stroke:#EA8C00,color:#92400E,stroke-width:2px,rx:12,ry:12
    classDef center fill:#F8FAFC,stroke:#94A3B8,color:#334155,stroke-width:1.5px,stroke-dasharray:4 3,font-weight:bold

    class G1 build
    class G2 decide
    class G3 prove
    class G4 learn
    class CENTER center

```

Goal	Collective business value
G1	Speed to market
G2	Decision timeliness
G3	Measurable effectiveness
G4	Compounding intelligence

## KPIs

The success of the Marketing Intelligence Platform is measured across four dimensions: speed to build, decision timeliness, measurable business effectiveness, and continuous learning.

Each goal has a primary KPI that measures its intended business outcome and a supporting KPI that provides additional insight into its effectiveness.

### KPI Overview

```mermaid
flowchart TB

    subgraph G1["G1 — Build faster"]
        direction LR
        A1["Marketing idea"] -->|Measure elapsed time| A2["Approved ready-to-build design"]
        A2 --- A3["↓ Time to design<br/>↑ Asset reuse"]
    end

    subgraph G2["G2 — Decide faster"]
        direction LR
        B1["Customer behavior"] -->|Measure elapsed time| B2["Actionable marketing decision"]
        B2 --- B3["↓ Decision latency<br/>↑ Timely decisions"]
    end

    subgraph G3["G3 — Prove it worked"]
        direction LR
        C1["All completed initiatives"] --> C2["Initiatives with credible outcome evidence"]
        C2 --- C3["↑ Evidence coverage<br/>↑ Incremental business value"]
    end

    subgraph G4["G4 — Learn from results"]
        direction LR
        D1["All new initiatives"] --> D2["Initiatives leveraging past learnings"]
        D2 --- D3["↑ Learning adoption<br/>↑ Results capture and availability"]
    end

    G1 ~~~ G2
    G2 ~~~ G3
    G3 ~~~ G4

    classDef build fill:#E8F0FE,stroke:#4285F4,color:#174EA6
    classDef decide fill:#F3E8FF,stroke:#9333EA,color:#581C87
    classDef prove fill:#DCFCE7,stroke:#16A34A,color:#14532D
    classDef learn fill:#FFF4E5,stroke:#EA8C00,color:#92400E

    classDef buildKPI fill:#DBEAFE,stroke:#4285F4,color:#174EA6,stroke-width:2px,font-weight:bold
    classDef decideKPI fill:#E9D5FF,stroke:#9333EA,color:#581C87,stroke-width:2px,font-weight:bold
    classDef proveKPI fill:#BBF7D0,stroke:#16A34A,color:#14532D,stroke-width:2px,font-weight:bold
    classDef learnKPI fill:#FED7AA,stroke:#EA8C00,color:#92400E,stroke-width:2px,font-weight:bold

    class A1,A2 build
    class B1,B2 decide
    class C1,C2 prove
    class D1,D2 learn

    class A3 buildKPI
    class B3 decideKPI
    class C3 proveKPI
    class D3 learnKPI

    style G1 fill:#F8FAFC,stroke:#93C5FD,color:#174EA6
    style G2 fill:#FAF5FF,stroke:#D8B4FE,color:#581C87
    style G3 fill:#F0FDF4,stroke:#86EFAC,color:#14532D
    style G4 fill:#FFFBEB,stroke:#FDBA74,color:#92400E
```

**Legend:** ↓ Lower is better · ↑ Higher is better

### What We Want to Measure

| Goal | Key Business Question | Desired Outcome |
| --- | --- | --- |
| **G1 — Build faster** | How quickly can we turn an idea into an approved design? | Reduced design time and increased asset reuse |
| **G2 — Decide faster** | How quickly can we respond to customer behavior? | Reduced decision latency and increased decision timeliness |
| **G3 — Prove it worked** | Can we demonstrate the actual business impact? | Increased evidence coverage and measurable business value |
| **G4 — Learn from results** | Are we getting smarter with every initiative? | Increased adoption of past learnings and availability of results |

### KPI Definitions

| Goal | Primary KPI | Supporting KPI |
| --- | --- | --- |
| **G1 — Build faster** | Time from marketing idea to approved ready-to-build design | Percentage of designs reusing existing assets |
| **G2 — Decide faster** | Time from customer behavior to actionable marketing decision | Percentage of decisions made within expected time |
| **G3 — Prove it worked** | Percentage of completed initiatives supported by credible evidence of business outcomes | Incremental business value demonstrated through experiments (revenue, conversion, retention) |
| **G4 — Learn from results** | Percentage of new initiatives leveraging past learnings | Percentage of completed initiatives whose results are captured and made available for future use |

### Measurement Guidelines

- Establish a baseline for each KPI.
- Agree on measurable targets with business stakeholders.
- Establish consistent measurement definitions and methods.
- Review KPI performance periodically and assess progress against agreed targets.

> **Note:** KPI baselines and targets are to be established in collaboration with business stakeholders.


## Non-goals

- **We don't train or operate models.** Client MLOps owns training, deployment,
  monitoring, and retraining.
- **We don't replace the CDP.** The client's customer data platform remains the
  system of record for profile, consent, identity, and audiences.
- **AI never makes the final call.** AI discovers, drafts, recommends, and
  explains. Humans approve strategies and business rules. Approved fixed rules
  determine numerical outcomes and may drive automated actions within defined
  limits.
- **We don't fake trust.** Self-declared approvals are not authenticated
  approvals. Communicate limitations until proper identity, access control, and
  approval mechanisms exist.

## Non-goals

The Marketing Intelligence Platform augments existing enterprise capabilities without replacing established systems, transferring business decision authority to AI, or bypassing governance controls.

### Responsibility Boundaries

```mermaid
flowchart TB
    subgraph PLATFORM["Marketing Intelligence Platform"]
        direction TB
        A["Discover · Design · Recommend · Explain"]
        B["Evaluate using approved fixed rules"]
        A ~~~ B
    end

    PLATFORM --- MLOPS
    PLATFORM --- CDP
    PLATFORM --- HUMAN
    PLATFORM --- TRUST

    subgraph MLOPS["Model lifecycle"]
        direction TB
        M1["Client MLOps"]
        M2["Train · Deploy<br/>Monitor · Retrain"]
        M1 --- M2
    end

    subgraph CDP["Customer data"]
        direction TB
        C1["Client CDP"]
        C2["Profile · Consent<br/>Identity · Audiences"]
        C1 --- C2
    end

    subgraph HUMAN["Decision authority"]
        direction TB
        H1["Authorized humans"]
        H2["Approve strategies<br/>and business rules"]
        H1 --- H2
    end

    subgraph TRUST["Trust and governance"]
        direction TB
        T1["Authenticated controls"]
        T2["Identity · Access control<br/>Verified approvals"]
        T1 --- T2
    end

    classDef platform fill:#DBEAFE,stroke:#2563EB,color:#1E40AF,stroke-width:2px
    classDef owner fill:#F1F5F9,stroke:#64748B,color:#334155,font-weight:bold
    classDef responsibility fill:#FFFFFF,stroke:#CBD5E1,color:#334155

    class A,B platform
    class M1,C1,H1,T1 owner
    class M2,C2,H2,T2 responsibility

    style PLATFORM fill:#EFF6FF,stroke:#2563EB,stroke-width:2px,color:#1E40AF
    style MLOPS fill:#F8FAFC,stroke:#94A3B8,stroke-dasharray:5 3,color:#334155
    style CDP fill:#F8FAFC,stroke:#94A3B8,stroke-dasharray:5 3,color:#334155
    style HUMAN fill:#F8FAFC,stroke:#94A3B8,stroke-dasharray:5 3,color:#334155
    style TRUST fill:#F8FAFC,stroke:#94A3B8,stroke-dasharray:5 3,color:#334155
```

*The diagram represents responsibility and authority boundaries, not technical integrations or deployment boundaries.*

### Non-goal Definitions

#### NG1 — We don't train or operate models

Client MLOps owns training, deployment, monitoring, and retraining.

**Boundary principle:** Design, not operate.

#### NG2 — We don't replace the CDP

The client's customer data platform remains the system of record for profile, consent, identity, and audiences.

**Boundary principle:** Use, not own.

#### NG3 — AI never makes the final call

AI discovers, drafts, recommends, and explains. Humans approve strategies and business rules. Approved fixed rules determine numerical outcomes and may drive automated actions within defined limits.

**Boundary principle:** Recommend, not authorize.

#### NG4 — We don't fake trust

Self-declared approvals are not authenticated approvals. Communicate limitations until proper identity, access control, and approval mechanisms exist.

**Boundary principle:** Verify, not assume.

### Boundaries at a Glance

| Non-goal | Boundary | Principle |
| --- | --- | --- |
| NG1 — Model lifecycle | Client MLOps retains operational ownership | Design, not operate |
| NG2 — Customer data | Client CDP remains the system of record | Use, not own |
| NG3 — Decision authority | Humans retain approval authority; approved fixed rules govern deterministic execution | Recommend, not authorize |
| NG4 — Trust and governance | Trust requires authenticated identity, access control, and approvals | Verify, not assume |

> **Note:** These boundaries do not prohibit automation. They ensure that automation operates within approved business rules, defined limits, and appropriate governance controls without transferring approval authority to AI.


## Use case index

Full summaries are in [use-cases.md](use-cases.md).

| Range | Plane | Use cases |
| --- | --- | --- |
| UC-01–UC-09 | Design plane (Aurora Model Studio) | UC-01 catalog, UC-02 reuse, UC-03 feasibility, UC-04 targeting, UC-05 features, UC-06 experiment design, UC-07 handoff, UC-08 explainability, UC-09 re-import |
| UC-10–UC-15 | Runtime plane (Aurora Intelligence) | UC-10 ingest, UC-11 signals, UC-12 decisions, UC-13 activation, UC-14 experiments, UC-15 agent workforce |
| UC-16 | Both planes | PerformanceReport feedback loop |

## Drift test

> **Does this help a marketing idea become a proven result faster?**

Every new capability must cite a goal (G1–G4) and a use case (UC-01–UC-16). A
capability that cannot cite both is out of scope until this charter is changed.
