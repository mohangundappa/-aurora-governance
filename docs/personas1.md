# Personas & Jobs-to-be-Done

**Status:** Confirmed.  

## 1. Purpose

Aurora helps marketing teams turn ideas into approved designs, activate decisions, prove business value, and reuse what they learn. This document defines **who does what, who approves, and where responsibility stops**.

Personas represent responsibilities, not job titles. One person may hold several roles, but authorship, approval and execution remain distinct.

## 2. Who does what?

| Persona         | Jobs-to-be-done and expected outcome | Accountability boundary |
| --- | --- | --- |
| **P1 · Marketing Strategist** | Capture intent, audience and hypothesis; discover similar initiatives; agree success criteria before launch; learn from verdicts. | Owns marketing intent and proposed success measures, not technical design or approval. |
| **P2 · Marketing Business Owner** | Approve strategy, metrics, baselines and rules; confirm design fit; authorize verdicts; review portfolio value. | Owns business outcomes and consequential business approvals, not design or compliance review. |
| **P3 · CI Analyst** | Discover assets; assess reuse fit and gaps; propose metrics and baselines; review performance evidence; capture reusable learnings. | Owns insight, reuse decisions and evidence review, not technical design or business approval. |
| **P4 · Data Scientist** | Check data feasibility; reuse features and signals; author targeting, labels, features and signal definitions; design experiments; hand off an immutable, versioned package. | Owns technical design, not approval, model operations or applying runtime configuration. |
| **P5 · Governance Approver** | Review evidence, data use, consent and policy; reconstruct versions and approvals; disclose unauthenticated approvals. | Protects all goals and may block noncompliant designs or rules; does not own business outcomes. |
| **P6 · Client MLOps Engineer** | Receive a versioned, content-hashed design; train, evaluate and deploy; supply weights and evidence; monitor, retrain and roll back. | Owns model lifecycle in the client environment, outside Aurora. |
| **P7 · Marketing Operations** | Configure channels; activate with consent; monitor experiment assignment, exposure and guardrails; investigate delivery failures. | Owns campaign execution, not business rules, the CDP or platform infrastructure. |
| **P8 · Platform Operator / Administrator** | Apply approved configuration; manage tenants, environments, access and health; route definition changes to their author and approver. | Owns platform operations; never authors or approves business definitions. |

## 3. How the personas work together

**Example — Aurora Hotels:** Re-engage loyalty members who browsed suites but did not book within seven days. The team discovers existing booking-intent signals and prior experiments before designing anything new.

```mermaid
flowchart TD
    subgraph D["Model Studio — Design plane"]
        direction TB
        A["1 · P1: Define marketing intent"] --> B["2 · P3 proposes metrics and baseline<br/>P2 approves before launch"]
        B --> C["3 · P3: Discover and assess reuse"]
        C --> E["4 · P4: Check feasibility and author design"]
        E --> F["5 · P5: Compliance review; may block<br/>P2: Approve design handoff"]
    end
    subgraph M["Client MLOps — Outside Aurora"]
        G["6 · P6: Train, evaluate and deploy"]
    end
    subgraph R["Intelligence — Runtime plane"]
        H["7 · P8: Apply approved configuration<br/>P7: Configure channels"] --> I["8 · Compute signals, decide, activate<br/>with consent; run guarded experiments"]
        I --> J["9 · Emit PerformanceReport"]
    end
    subgraph L["Model Studio — Evaluate and learn"]
        K["10 · Deterministic verdict evaluation<br/>AI summarizes; P3 reviews"] --> N["11 · P2: Authorize verdict"]
        N --> O["12 · P3 + P1: Reuse learnings"]
    end
    F -->|Approved immutable design| G
    G -->|Weights and evaluation evidence| H
    J -->|Performance evidence| K
    O -.->|Next initiative| A
    classDef design fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A;
    classDef approval fill:#FEF3C7,stroke:#D97706,color:#78350F;
    classDef external fill:#F1F5F9,stroke:#64748B,color:#334155;
    classDef runtime fill:#DCFCE7,stroke:#16A34A,color:#14532D;
    classDef learning fill:#EDE9FE,stroke:#7C3AED,color:#4C1D95;
    class A,B,C,E design;
    class F,N approval;
    class G external;
    class H,I,J runtime;
    class K,O learning;
```

**Plane boundary:** Intelligence produces performance evidence. Model Studio evaluates it. Authorized humans remain accountable for consequential actions. P5 governance and P8 platform operations span both planes; P6 is external.

## 4. Decision rights — define, author, approve, apply

Signal definitions illustrate how responsibilities stay separate. The Business Owner approves business use, and Governance reviews data use and policy. Both requirements must be satisfied before the operator applies the approved version.

```mermaid
flowchart TD
    A["P1 · Define intent"] --> B["P3 · Provide customer insight"]
    B --> C["P4 · Author signal definition"]
    C --> D["P2 · Approve business use"]
    D --> E["P5 · Review consent and policy"]
    E -->|Cleared| F["P8 · Apply approved version"]
    E -.->|Blocked: revise| C
    F --> G["Intelligence runtime"]
    classDef business fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A;
    classDef author fill:#EDE9FE,stroke:#7C3AED,color:#4C1D95;
    classDef approval fill:#FEF3C7,stroke:#D97706,color:#78350F;
    classDef runtime fill:#DCFCE7,stroke:#16A34A,color:#14532D;
    class A business;
    class B,C author;
    class D,E approval;
    class F,G runtime;
```

The same separation applies to business rules and design handoff. P4 authors; P2 approves; P5 reviews and may block. P6 decides model lifecycle activities, P7 campaign activation, and P8 platform access and tenants within their respective responsibilities.

## 5. How outcomes drive learning

Success metrics and baselines are agreed before launch. Approved deterministic thresholds evaluate the evidence; AI may explain it but does not determine the verdict.

```mermaid
flowchart TD
    A["Intelligence: PerformanceReport"] --> B["Model Studio: Approved deterministic rules"]
    B --> C["Calculated verdict"]
    C --> D["P3 reviews evidence<br/>AI summarizes findings"]
    D --> E{"P2 authorizes?"}
    E -->|Not authorized| H["No consequential action"]
    E -->|Promote| P["Proven asset<br/>Rank higher for reuse"]
    E -->|Iterate| I["New iteration<br/>Attach existing evidence"]
    E -->|Retire| R["Withdraw from active use<br/>Retain learnings"]
    P --> L["P1 + P3: Reuse learnings"]
    I --> L
    R --> L
    classDef evidence fill:#CFFAFE,stroke:#0891B2,color:#155E75;
    classDef design fill:#EDE9FE,stroke:#7C3AED,color:#4C1D95;
    classDef approval fill:#FEF3C7,stroke:#D97706,color:#78350F;
    classDef promote fill:#DCFCE7,stroke:#16A34A,color:#14532D;
    classDef retire fill:#F1F5F9,stroke:#64748B,color:#334155;
    class A evidence;
    class B,C,D,L design;
    class E,I approval;
    class P promote;
    class R,H retire;
```

Promote means credible value against agreed metrics; Iterate means promising, mixed or insufficient evidence or a fixable gap; Retire means value is not delivered or has decayed.

## 6. Contribution to charter goals

**● Primary** · ○ Supporting · — No direct contribution.

| Persona | G1 Build faster | G2 Decide faster | G3 Prove it worked | G4 Learn from results |
| --- | :---: | :---: | :---: | :---: |
| P1 Strategist | ● | ○ | ● | ○ |
| P2 Business Owner | ○ | ○ | ● | ● |
| P3 CI Analyst | ● | ○ | ● | ● |
| P4 Data Scientist | ● | ○ | ● | ○ |
| P5 Governance | — | — | ○ | — |
| P6 Client MLOps | ○ | ● | ○ | — |
| P7 Marketing Ops | — | ● | ○ | — |
| P8 Platform Operator | — | ○ | — | — |

P5 protects all four goals through policy and compliance without owning a delivery outcome.

## 7. Non-negotiable boundaries

- **Model operations:** Client MLOps owns training, deployment, monitoring and retraining; Aurora hands off designs, not models.
- **CDP:** The client's CDP remains the system of record for profile, consent, identity and audiences.
- **AI:** Discovers, drafts, recommends and explains. Humans approve strategies, rules and verdicts. Approved fixed rules determine numerical outcomes and may drive automated actions within defined limits.
- **Trust:** Approval provenance must be traceable. Self-declared, unauthenticated approvals are explicitly labeled; trust is never fabricated.

---

*Reference note: This reading version condenses the locked persona baseline. The full baseline remains the authority for individual JTBD IDs, current problems, examples, the detailed decision-rights matrix, design decisions, stakeholder validation questions V1–V13 and completion criteria.*
