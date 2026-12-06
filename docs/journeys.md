# End-to-End Business Journeys

**Status:** Draft — Pending validation

**Prerequisites:** Vision, Goals, KPIs, Non-goals and Personas & Jobs-to-be-Done.

## 1. Purpose

Business journeys describe how people, the platform and external systems work together to achieve a business outcome.

While personas describe **who** we are building for and **what** they need to accomplish, business journeys describe **how** they work together from beginning to end.

The purpose of this document is to:

- Validate the platform's vision through realistic business scenarios.
- Understand how personas collaborate.
- Identify responsibilities and handoffs.
- Establish boundaries between the design plane, runtime plane and external systems.
- Understand what happens when things go wrong.
- Identify the business capabilities required to support each journey.
- Connect business outcomes to the platform's goals and KPIs.

This document focuses on business activities and outcomes, not detailed technical implementation.

## 2. Business Journeys at a Glance

| ID | Journey | Business Question | Primary Goals |
|---|---|---|---|
| BJ-01 | New Marketing Initiative | Can we turn a new marketing idea into a proven business outcome? | G1, G2, G3, G4 |
| BJ-02 | Reuse-First Marketing Initiative | Can we deliver faster by reusing what already exists? | G1, G4 |
| BJ-03 | Underperforming Initiative | Can we learn from poor or inconclusive results and take appropriate action? | G3, G4 |

These three journeys collectively validate the complete business lifecycle.

```mermaid
flowchart LR
    A[Marketing Idea] --> B{Suitable reusable assets?}
    B -->|No| C[BJ-01: Design new solution]
    B -->|Yes| D[BJ-02: Reuse and adapt]
    C --> E[Approve and implement]
    D --> E
    E --> F[Marketing decisions and execution]
    F --> G[Measure actual performance]
    G --> H{Performance verdict}
    H -->|Promote| I[Reuse or expand after approval]
    H -->|Iterate or Retire| J[BJ-03: Review and act]
    I --> K[Capture learnings]
    J --> K
    K --> A
```

## 3. Participants and System Boundaries

### 3.1 Personas

| ID | Persona | Responsibility |
|---|---|---|
| P1 | Marketing Strategist | Identifies marketing opportunities and proposes initiatives. |
| P2 | Marketing Business Owner | Owns investment decisions and business outcomes. |
| P3 | CI Analyst | Discovers customer insights, reusable assets and past learnings. |
| P4 | Data Scientist | Designs feasible and measurable solutions. |
| P5 | Governance Approver | Reviews applicable risks, policies and compliance requirements. |
| P6 | Client MLOps Engineer | Implements and operates models in client-owned systems. |
| P7 | Marketing Operations | Monitors marketing decisions and business performance. |
| P8 | Platform Operator | Configures and operates the platform reliably. |

### 3.2 Platform and External Systems

| Component | Responsibility |
|---|---|
| Model Studio — Design Plane | Discover, reuse, design, review and prepare implementation blueprints. Evaluate performance reports and capture learnings. |
| Intelligence — Runtime Plane | Process customer signals, evaluate approved decision logic and emit PerformanceReports. |
| Client MLOps | Train, deploy, monitor and maintain models. |
| CDP | Provide customer data, segments and applicable customer activation capabilities. |
| Marketing Platforms | Execute marketing campaigns and provide campaign performance data. |
| Human Decision Authorities | Approve strategies, designs, rules and consequential business actions. |

```mermaid
flowchart TB
    subgraph People["Human Responsibilities"]
        A[Marketing and CI Teams]
        B[Data Science]
        C[Business and Governance Approvers]
    end

    subgraph Platform["Our Platform"]
        D["Model Studio — Design Plane"]
        E["Intelligence — Runtime Plane"]
        E -->|PerformanceReport| D
        D -->|Approved runtime definitions| E
    end

    subgraph External["Client-Owned Systems"]
        F[Client MLOps]
        G[CDP]
        H[Marketing Platforms]
    end

    A --> D
    B --> D
    C -->|Human approvals| D
    D -->|Implementation blueprint| F
    F -->|Applicable model outputs| E
    G -->|Customer signals and context| E
    E -->|Approved decision outcomes| H
    H -->|Performance data| E
```

These are logical responsibility and information flows. They do not imply finalized APIs, deployment architecture or integration mechanisms.

---

# 4. BJ-01 — New Marketing Initiative

## 4.1 Business Scenario

A Marketing Strategist wants to re-engage customers who have not made a purchase in the last six months.

The organization wants to identify suitable customers, determine an appropriate marketing action and measure whether the initiative generates incremental business value.

## 4.2 Business Objective

Turn a new marketing idea into a feasible, approved and measurable solution without unnecessary duplication of existing work.

## 4.3 Trigger

A Marketing Strategist identifies a new business opportunity.

## 4.4 Expected Outcome

- An approved, ready-to-build solution.
- Timely marketing decisions based on customer behavior.
- Credible evidence of business outcomes.
- Reusable knowledge for future initiatives.

## 4.5 Journey Visualization

```mermaid
flowchart TD
    A[Identify marketing opportunity] --> B[Define business objectives]
    B --> C[Discover existing assets and learnings]
    C --> D{Can existing assets be reused?}

    D -->|Yes| E[BJ-02: Reuse-First Journey]
    D -->|No| F[Design new solution]

    F --> G[Define experiment and success criteria]
    G --> H{Feasible and approved?}

    H -->|No| I[Revise or stop initiative]
    I -->|Revise| F

    H -->|Yes| J[Hand off approved blueprint]
    J --> K[Client implements solution]
    K --> L[Prepare approved runtime configuration]
    L --> M[Evaluate customer signals]
    M --> N[Execute marketing action]
    N --> O[Collect actual performance]
    O --> P[Intelligence emits PerformanceReport]
    P --> Q[Model Studio evaluates results]
    Q --> R{Performance verdict}

    R -->|Promote| S[Review and authorize reuse]
    R -->|Iterate or Retire| T[BJ-03: Underperforming Initiative]

    S --> U[Capture learnings]
    T --> U
    U --> V[Inform next marketing initiative]
```

## 4.6 Successful Path

| Step | Responsible Persona | Business Activity | System / Plane | Expected Output |
|---|---|---|---|---|
| 1 | P1 — Marketing Strategist | Identify the marketing opportunity. | Model Studio | Marketing idea |
| 2 | P2 — Business Owner | Establish business objectives and priorities. | Model Studio | Business direction |
| 3 | P3 — CI Analyst | Discover existing segments, models, features and experiments. | Model Studio | Discovery findings |
| 4 | P4 — Data Scientist | Assess feasibility and design a new solution when existing assets are insufficient. | Model Studio | Proposed solution |
| 5 | P4 — Data Scientist, P3 — CI Analyst | Define the experiment, baseline and success criteria. | Model Studio | Measurement plan |
| 6 | P2, P5 and designated technical approvers | Review and approve the initiative within their respective authority. | Model Studio | Approval decisions |
| 7 | P4 — Data Scientist | Prepare and hand off the approved implementation blueprint. | Model Studio | Implementation package |
| 8 | P6 — Client MLOps Engineer | Implement, train and deploy models where required. | Client systems | Working production solution |
| 9 | P8 — Platform Operator | Apply approved signal definitions and runtime configurations. | Intelligence | Runtime readiness |
| 10 | Intelligence | Evaluate customer signals using approved decision logic. | Runtime plane | Marketing decision |
| 11 | P7 — Marketing Operations / External systems | Execute or monitor authorized marketing actions. | Marketing platforms | Marketing activity |
| 12 | Intelligence | Emit a PerformanceReport using available performance data. | Runtime plane | PerformanceReport |
| 13 | Model Studio | Evaluate the report using approved deterministic criteria. | Design plane | Performance verdict |
| 14 | P2 — Business Owner and applicable approvers | Review the verdict and authorize consequential follow-up actions. | Human decision authority | Business decision |
| 15 | P3 — CI Analyst, P1 — Marketing Strategist | Capture validated learnings for future initiatives. | Model Studio | Reusable knowledge |

Not every initiative requires a new machine learning model. Model implementation steps apply only when required by the approved solution.

## 4.7 Unhappy Paths

| Scenario | Expected Behavior | Responsible Persona |
|---|---|---|
| Business objectives are unclear. | Request clarification before progressing into solution design. | P1, P2 |
| Required customer data is unavailable. | Identify the gap and revise or stop the proposed solution. | P3, P4 |
| No suitable reusable assets exist. | Continue with a new design and record why reuse was not possible. | P3, P4 |
| Proposed solution is technically infeasible. | Revise the solution or stop the initiative. | P4 |
| Governance approval is rejected. | Do not proceed past the applicable approval gate until concerns are resolved. | P5 |
| Implementation fails or is delayed. | Record the issue and prevent premature activation. | P6 |
| Runtime configuration is invalid. | Prevent activation of the invalid configuration and investigate. | P8 |
| Customer signals cannot be processed. | Follow the approved failure-handling policy and make the exception visible. | P8 |
| Marketing action fails. | Investigate the business or integration exception. | P7, P8 |
| Performance evidence is insufficient. | Do not claim success or authorize promotion without sufficient evidence. | P3, P4, P2 |

## 4.8 Goals and KPIs

| Goal | KPI |
|---|---|
| G1 — Build faster | Time from idea to approved, ready-to-build design. |
| G2 — Decide faster | Time from customer behavior to an actionable marketing decision. |
| G3 — Prove it worked | Whether the initiative is supported by credible, measurable business evidence. |
| G4 — Learn from results | Whether validated results and learnings are captured for future reuse. |

## 4.9 Journey Completion Criteria

The journey is complete when:

- The initiative has an approved design or a documented decision not to proceed.
- Implementation and operational responsibilities are understood.
- Actual performance has been evaluated where the initiative was executed.
- The resulting verdict and applicable human decisions are documented.
- Available learnings are captured for future use.

---

# 5. BJ-02 — Reuse-First Marketing Initiative

## 5.1 Business Scenario

A Marketing Strategist wants to re-engage a different group of inactive customers.

A similar initiative was previously designed, implemented and successfully evaluated.

Instead of starting from scratch, the marketing team wants to determine whether existing assets and validated learnings can be reused.

## 5.2 Business Objective

Reduce design time and unnecessary work by discovering, validating and reusing suitable existing assets.

## 5.3 Trigger

A new marketing opportunity has similarities to an existing solution, model, segment, experiment or design.

## 5.4 Expected Outcome

A validated solution that leverages existing assets where appropriate and reaches implementation readiness faster than a comparable new design.

## 5.5 Journey Visualization

```mermaid
flowchart TD
    A[New marketing opportunity] --> B[Discover existing assets]
    B --> C{Relevant assets found?}

    C -->|No| D[BJ-01: New Design Journey]
    C -->|Yes| E[Review historical performance]

    E --> F[Validate suitability for new context]
    F --> G{Suitable for reuse?}

    G -->|No| D
    G -->|Yes| H{Adaptation required?}

    H -->|No| I[Prepare reuse proposal]
    H -->|Yes| J[Adapt existing design]
    J --> I

    I --> K[Define measurement criteria]
    K --> L{Required approvals obtained?}

    L -->|No| M[Revise or stop]
    M -->|Revise| F

    L -->|Yes| N[Handoff and implementation]
    N --> O[Execute and measure]
    O --> P[Evaluate PerformanceReport]
    P --> Q[Capture new evidence and learnings]
    Q --> R[Improve future reuse decisions]
    R --> B
```

## 5.6 Successful Path

| Step | Responsible Persona | Business Activity | System / Plane | Expected Output |
|---|---|---|---|---|
| 1 | P1 — Marketing Strategist | Describe the new marketing opportunity. | Model Studio | Marketing idea |
| 2 | P3 — CI Analyst | Search for relevant existing assets and past initiatives. | Model Studio | Reuse candidates |
| 3 | P3 — CI Analyst | Review historical outcomes and supporting performance evidence. | Model Studio | Reuse assessment |
| 4 | P4 — Data Scientist | Validate whether existing assets are suitable for the new context. | Model Studio | Feasibility assessment |
| 5 | P4 — Data Scientist | Reuse or adapt the existing design. | Model Studio | Reuse-based blueprint |
| 6 | P4, P3 | Establish success criteria for the new initiative. | Model Studio | Measurement plan |
| 7 | P2, P5 and designated technical approvers | Review required business, technical and governance decisions. | Model Studio | Approval decisions |
| 8 | P6 — Client MLOps Engineer | Implement or adapt the solution where necessary. | Client systems | Working solution |
| 9 | P8, P7 and applicable systems | Configure, operate and monitor the approved solution. | Intelligence / Marketing platforms | Operational results |
| 10 | Intelligence | Emit the PerformanceReport. | Runtime plane | Performance evidence |
| 11 | Model Studio | Evaluate results using approved criteria. | Design plane | Performance verdict |
| 12 | P2, P3 | Review outcomes and capture updated knowledge about asset effectiveness. | Model Studio | Updated reusable learnings |

## 5.7 Types of Reuse

| Reusable Asset | Example |
|---|---|
| Customer segment | Previously defined inactive-customer segment. |
| Model | Existing customer propensity model. |
| Feature | Previously defined customer purchase-frequency feature. |
| Signal definition | Approved definition of a customer becoming inactive. |
| Decision rule | Existing customer eligibility rule. |
| Experiment design | Previously validated treatment and control approach. |
| Technical blueprint | Existing implementation design. |
| Business learning | Evidence that a particular offer was effective for a specific customer group. |

These are examples of reusable assets, not a commitment to implement a separate repository or service for every asset type.

## 5.8 Reuse Decision Principles

```mermaid
flowchart LR
    A[Existing Asset] --> B[Relevance]
    B --> C[Data Compatibility]
    C --> D[Performance Evidence]
    D --> E[Governance Suitability]
    E --> F{Reuse Decision}
    F -->|Suitable| G[Reuse]
    F -->|Changes needed| H[Adapt]
    F -->|Unsuitable| I[Design New]
```

An existing asset should not be reused simply because it exists.

Its relevance, data compatibility, historical performance, business context and applicable governance restrictions must be considered.

Past success is useful evidence, but does not guarantee success in a new context.

## 5.9 Unhappy Paths

| Scenario | Expected Behavior | Responsible Persona |
|---|---|---|
| No relevant asset exists. | Continue through BJ-01. | P3 |
| Existing asset is outdated. | Determine whether adaptation is appropriate or a new design is required. | P3, P4 |
| Asset has insufficient performance evidence. | Require additional validation before treating it as proven. | P3, P4 |
| Customer population is significantly different. | Reassess suitability and measurement requirements. | P4 |
| Asset is restricted by policy or tenant boundaries. | Do not reuse without applicable authorization. | P5 |
| Reusing the asset requires more effort than designing a new one. | Evaluate alternatives and document the decision. | P4, P2 |
| Reuse proposal is rejected. | Revise the proposal or proceed with a new design. | P4, applicable approvers |
| Reused asset underperforms. | Follow BJ-03 and capture the contextual learning. | P2, P3, P4 |

## 5.10 Goals and KPIs

| Goal | KPI |
|---|---|
| G1 — Build faster | Time from idea to approved design compared with a comparable new-design initiative. |
| G1 — Build faster | Percentage of designs that reuse existing assets. |
| G4 — Learn from results | Percentage of new initiatives that leverage validated historical learnings. |

Supporting measures include the effort saved through reuse and the subsequent performance of reused assets.

## 5.11 Journey Completion Criteria

The journey is complete when:

- Reuse candidates have been evaluated for suitability.
- The reuse, adaptation or new-design decision is documented.
- Required approvals have been obtained before implementation.
- Actual performance has been evaluated where the initiative was executed.
- Updated knowledge about the reused assets is available for future initiatives.

---

# 6. BJ-03 — Underperforming Initiative

## 6.1 Business Scenario

A previously launched customer re-engagement initiative is not delivering the expected business results.

For example, the campaign may have increased customer engagement without generating sufficient incremental revenue to justify its cost.

The marketing team needs to understand what happened and determine whether the initiative should be improved, evaluated further or retired.

## 6.2 Business Objective

Use actual performance evidence to make informed decisions, avoid continuing ineffective initiatives and capture learnings for future marketing opportunities.

## 6.3 Trigger

One or more of the following conditions occur:

- The evaluation period is completed.
- Performance falls below approved success criteria.
- Operational monitoring identifies a business performance concern.
- A scheduled or authorized performance review is initiated.

The applicable trigger mechanisms must align with the existing charter and UC-16.

## 6.4 Expected Outcome

An evidence-based verdict, an authorized follow-up decision and reusable knowledge about what worked, what did not and why.

## 6.5 Journey Visualization

```mermaid
flowchart TD
    A[Actual production performance] --> B[Intelligence emits PerformanceReport]
    B --> C[Model Studio receives report]
    C --> D{Evidence sufficient?}

    D -->|No| E[Request additional evidence or review]
    E --> C

    D -->|Yes| F[Evaluate approved success criteria]
    F --> G{Deterministic verdict}

    G -->|Promote| H[Consider continued or expanded use]
    G -->|Iterate| I[Investigate and propose improvements]
    G -->|Retire| J[Propose discontinuation]

    H --> K[Authorized human review]
    I --> K
    J --> K

    K --> L{Follow-up action approved?}
    L -->|No| M[Record decision and maintain authorized state]

    L -->|Yes| N{Authorized action}
    N -->|Promote| O[Continue or expand within approved limits]
    N -->|Iterate| P[Return to solution design]
    N -->|Retire| Q[Coordinate controlled retirement]

    M --> R[Capture evidence and rationale]
    O --> R
    P --> R
    Q --> R
    R --> S[Make learnings available for future initiatives]
```

Promote remains a possible outcome if sufficient evidence demonstrates that the initiative meets the approved success criteria, even when the original review was triggered by a performance concern.

## 6.6 Successful Path

| Step | Responsible Persona / System | Business Activity | System / Plane | Expected Output |
|---|---|---|---|---|
| 1 | P7 — Marketing Operations | Monitor actual marketing performance. | Marketing platforms / Intelligence | Performance observations |
| 2 | Client systems and data owners | Provide applicable model and campaign performance data. | External systems | Performance data |
| 3 | Intelligence | Emit a PerformanceReport linked to the original initiative. | Runtime plane | PerformanceReport |
| 4 | Model Studio | Validate that the report is sufficient for evaluation. | Design plane | Evaluation readiness |
| 5 | Model Studio | Evaluate approved success criteria using deterministic rules. | Design plane | Promote, Iterate or Retire verdict |
| 6 | P3 — CI Analyst | Analyze results and identify relevant business learnings. | Model Studio | Performance insights |
| 7 | P4 — Data Scientist | Assess possible technical or design improvements. | Model Studio | Improvement assessment |
| 8 | P2 — Business Owner | Review business value and determine the appropriate follow-up action. | Human decision authority | Business decision |
| 9 | P5 — Governance Approver | Review applicable risks and governance requirements for consequential changes. | Applicable approval process | Governance decision |
| 10 | P6, P7, P8 | Implement the authorized follow-up action within their respective responsibilities. | Client systems / Runtime plane | Authorized operational change |
| 11 | P3 — CI Analyst | Capture actual performance, contextual learnings and decision rationale. | Model Studio | Reusable knowledge |
| 12 | P1 — Marketing Strategist | Use the learnings to inform future marketing opportunities. | Model Studio | Better-informed initiative |

## 6.7 Performance Feedback Loop

The PerformanceReport is the mechanism through which actual production performance flows from Intelligence back to Model Studio.

```mermaid
sequenceDiagram
    participant External as Client Systems
    participant INT as Intelligence - Runtime Plane
    participant MS as Model Studio - Design Plane
    participant Analyst as CI Analyst / Data Scientist
    participant Owner as Business Owner
    participant Ops as Operations / MLOps

    External->>INT: Provide applicable performance data
    INT->>MS: Emit PerformanceReport
    MS->>MS: Validate evidence and evaluate approved criteria
    MS->>Analyst: Present verdict and supporting evidence
    Analyst->>Owner: Provide insights and recommendations
    Owner->>Owner: Review and authorize follow-up action
    Owner->>Ops: Communicate authorized action
    Ops-->>MS: Provide applicable action status
    MS->>MS: Capture evidence and learnings
```

### Logical Information Requirements

A PerformanceReport should provide sufficient information to evaluate an initiative against its approved success criteria.

Examples include:

| Information | Purpose |
|---|---|
| Initiative reference | Associates results with the original marketing initiative. |
| Model or design reference | Identifies the solution being evaluated. |
| Experiment reference | Associates results with the applicable experiment. |
| Evaluation period | Establishes the timeframe of the results. |
| Baseline and actual metrics | Enables meaningful comparison. |
| Evidence quality information | Helps determine whether the results are sufficient for evaluation. |
| Applicable performance context | Helps explain limitations, exceptions or environmental changes. |

These are logical information needs, not a new PerformanceReport schema. Validate them against the existing UC-16 contract.

## 6.8 Performance Verdicts

| Verdict | Meaning | Potential Follow-up Action |
|---|---|---|
| Promote | Sufficient evidence meets approved success criteria. | Continue, expand or consider broader reuse. |
| Iterate | Evidence indicates that improvement or further experimentation is appropriate. | Review, redesign and evaluate again. |
| Retire | Evidence meets approved retirement criteria. | Coordinate controlled discontinuation and capture learnings. |

A calculated verdict is not the same as an authorized operational action.

- Model Studio evaluates the evidence and produces the verdict.
- AI may summarize and explain the results.
- Authorized humans remain accountable for consequential business decisions.
- Operations and MLOps teams implement authorized changes within their responsibility boundaries.

Missing or inconclusive evidence must not be represented as proof of success or failure. Follow the existing evaluation and exception-handling rules rather than inventing a new verdict.

## 6.9 Unhappy Paths

| Scenario | Expected Behavior | Responsible Persona / System |
|---|---|---|
| PerformanceReport is missing or delayed. | Identify the missing evidence and investigate the cause. | P8, performance data owners |
| PerformanceReport is incomplete or invalid. | Do not proceed with unsupported evaluation; request correction. | Model Studio, P3 |
| Results are statistically inconclusive. | Do not claim a proven outcome; seek additional evidence as appropriate. | P3, P4 |
| Performance results conflict with other evidence. | Investigate the discrepancy before consequential action. | P3, P4 |
| Evaluation criteria are missing. | Do not invent success thresholds; obtain approved criteria. | P2, P4 |
| AI recommendation conflicts with the calculated verdict. | Retain the deterministic verdict and investigate the discrepancy. | P4, P8 |
| Follow-up action is rejected. | Record the decision and maintain or adjust the initiative only within existing authorized policies. | P2, P5 |
| Retirement requires dependent system changes. | Coordinate controlled retirement with relevant external owners. | P6, P7, P8 |
| Authorized operational change fails. | Follow the applicable incident and recovery process. | P6, P8 |
| An underperforming asset remains discoverable. | Preserve historical evidence and make its current suitability and status clear. | P3 |

## 6.10 Goals and KPIs

| Goal | KPI |
|---|---|
| G3 — Prove it worked | Percentage of completed initiatives with credible outcome evidence. |
| G4 — Learn from results | Percentage of completed initiatives whose results are captured for future use. |
| G4 — Learn from results | Percentage of subsequent initiatives leveraging validated historical learnings. |

A supporting operational measure could be the time from valid performance evidence becoming available to an authorized follow-up decision.

## 6.11 Journey Completion Criteria

The journey is complete when:

- Available performance evidence has been evaluated or its limitations documented.
- The verdict and supporting evidence are recorded.
- Applicable follow-up decisions have been authorized.
- Required actions are completed or tracked by their respective owners.
- Historical performance and learnings are available for future initiatives.

Retiring an initiative must not erase its historical performance evidence.

---

# 7. Combined Business Lifecycle

All three journeys participate in a common continuous learning lifecycle.

```mermaid
flowchart LR
    subgraph G1["G1 — Build Faster"]
        A[Idea] --> B[Discover and Reuse]
        B --> C[Design and Approve]
    end

    subgraph External["Client Implementation"]
        D[Implement Solution]
    end

    subgraph G2["G2 — Decide Faster"]
        E[Customer Signal] --> F[Approved Decision]
        F --> G[Marketing Action]
    end

    subgraph G3["G3 — Prove It Worked"]
        H[Collect Performance] --> I[PerformanceReport]
        I --> J[Evaluate Evidence]
    end

    subgraph G4["G4 — Learn from Results"]
        K[Promote / Iterate / Retire]
        K --> L[Authorize Follow-up]
        L --> M[Capture Learnings]
    end

    C --> D
    D --> E
    G --> H
    J --> K
    M --> A
```

| Stage | Business Output | Primary Responsibility |
|---|---|---|
| Idea | Marketing opportunity | Marketing Strategist |
| Discovery | Existing assets and insights | CI Analyst |
| Design | Ready-to-build blueprint | Data Scientist |
| Approval | Documented approval decisions | Authorized human approvers |
| Implementation | Working solution | Client MLOps and implementation teams |
| Decision | Actionable marketing decision | Intelligence, using approved rules |
| Execution | Marketing activity | Marketing platforms |
| Measurement | Actual performance evidence | Intelligence and external data owners |
| Evaluation | Performance verdict | Model Studio |
| Follow-up | Authorized business action | Business Owner and applicable approvers |
| Learning | Reusable knowledge | CI Analyst |

---

# 8. Common Business Guardrails

The following guardrails apply across all journeys.

| Principle | Expected Behavior |
|---|---|
| Reuse before rebuilding | Discover relevant existing assets before designing new solutions. |
| Validate before reusing | Existing assets must be suitable for the new business context. |
| Measure by design | Establish success criteria before execution. |
| Human decision authority | AI assists but does not independently authorize consequential decisions. |
| Deterministic evaluation | Approved rules determine numerical outcomes and performance verdicts. |
| Respect approval boundaries | Do not proceed past required approval gates without the applicable approval. |
| Transparent trust | Self-declared approvals must not be represented as authenticated authorizations. |
| Respect platform boundaries | Do not duplicate client MLOps, CDP or marketing execution responsibilities. |
| Separate business and platform operations | Operators apply approved business logic; they do not independently redefine it. |
| Make failures visible | Do not silently ignore missing data, processing failures or unsuccessful outcomes. |
| Preserve evidence | Retain the evidence and decision rationale necessary to support future learning. |
| Close the feedback loop | Actual performance must inform future marketing initiatives. |

## 9. Cross-Journey Persona Participation

| Persona | BJ-01: New Initiative | BJ-02: Reuse-First | BJ-03: Underperforming |
|---|---|---|---|
| P1 — Marketing Strategist | Primary | Primary | Supporting |
| P2 — Business Owner | Primary | Supporting | Primary |
| P3 — CI Analyst | Primary | Primary | Primary |
| P4 — Data Scientist | Primary | Primary | Primary |
| P5 — Governance Approver | Governance | Governance | Governance, where applicable |
| P6 — Client MLOps | External implementation | External implementation, where required | External operational changes |
| P7 — Marketing Operations | Operational | Operational | Primary |
| P8 — Platform Operator | Technical operations | Technical operations | Technical operations |

Primary participation does not imply ownership of every activity or decision within a journey.

## 10. Business Capability Candidates

The journeys identify the following preliminary business capability needs.

```mermaid
flowchart TB
    A[Business Journeys]

    A --> B[Discovery and Reuse]
    A --> C[Solution Design]
    A --> D[Decision Enablement]
    A --> E[Performance Measurement]
    A --> F[Continuous Learning]

    B --> B1[Asset Discovery and Suitability Assessment]
    C --> C1[Blueprint and Experiment Design]
    D --> D1[Signal and Approved Rule Evaluation]
    E --> E1[Performance Feedback and Evaluation]
    F --> F1[Knowledge Capture and Reuse]

    G[Governance and Human Approvals]
    H[Platform Operations and Reliability]

    G -.-> A
    H -.-> A
```

| Capability Area | Business Need |
|---|---|
| Initiative Management | Capture marketing ideas and business objectives. |
| Asset Discovery | Find relevant existing models, features, segments and prior designs. |
| Reuse Assessment | Determine whether existing assets are suitable for a new initiative. |
| Solution Design | Create feasible, ready-to-build designs. |
| Experiment Design | Establish measurable success criteria and evaluation approaches. |
| Governance and Approval | Support review, approval and decision accountability. |
| Implementation Handoff | Provide sufficient information for external implementation. |
| Decision Enablement | Evaluate customer behavior using approved logic. |
| Performance Feedback | Receive and associate actual performance with the original initiative. |
| Evidence Evaluation | Produce deterministic performance verdicts. |
| Continuous Learning | Preserve and reuse validated business learnings. |
| Platform Operations | Maintain reliable and appropriately configured platform operations. |

These are business capability candidates, not finalized features, services or architectural components.

They will serve as inputs to the next deliverable: Business Capability Map.

## 11. Validation Against Existing Use Cases

Review the business journeys against the existing UC-01–16 and ADRs.

For each journey step, identify:

- Existing use case or use cases that support the step.
- Responsible and supporting personas.
- Associated jobs-to-be-done IDs.
- System or plane responsible for the activity.
- Business inputs and expected outputs.
- Required approval and decision authority.
- Applicable exception paths.
- Business goals and KPIs supported.

Pay particular attention to:

| Existing Use Cases | Validation Focus |
|---|---|
| UC-01–09 | Discovery, reuse, design, governance and implementation handoff, where applicable. |
| UC-10–15 | Signal processing, runtime decision-making, platform operations and exception handling, according to their actual definitions. |
| UC-16 | PerformanceReport emission, design-plane evaluation, verdict generation and continuous learning. |

Do not assume that every journey step requires a separate use case.

Do not introduce new use cases, features or architectural components until a genuine gap has been identified and validated.

## 12. Open Questions

| ID | Area | Question |
|---|---|---|
| BJ-V01 | Journey Entry | What minimum information is required to initiate a marketing idea? |
| BJ-V02 | Reuse | What criteria determine whether an existing asset is suitable for reuse? |
| BJ-V03 | Stage Gates | Where do existing approval gates occur within each journey? |
| BJ-V04 | Decision Rights | Who approves technical designs, signal definitions, decision rules and operational changes? |
| BJ-V05 | Implementation Handoff | What information and readiness confirmations are required from client MLOps? |
| BJ-V06 | Runtime Activation | Who authorizes activation of an approved initiative? |
| BJ-V07 | External Integration | Which systems provide customer signals, model outputs and campaign performance? |
| BJ-V08 | Failure Handling | What approved behavior applies when runtime processing or marketing activation fails? |
| BJ-V09 | Performance Feedback | Confirm the PerformanceReport producers, source systems, submission responsibilities and evaluation process. |
| BJ-V10 | Insufficient Evidence | How does the existing evaluation model handle incomplete, invalid or inconclusive results? |
| BJ-V11 | Verdict Authorization | Which follow-up actions require additional human approval? |
| BJ-V12 | Retirement | Who coordinates retirement across the platform and dependent external systems? |
| BJ-V13 | Knowledge Reuse | How do future initiatives discover validated learnings and distinguish suitable assets from retired or restricted assets? |
| BJ-V14 | KPI Accountability | Who owns measurement and reporting of each KPI across the journeys? |

Resolve these questions against existing documentation and stakeholder responsibilities before locking the deliverable.

## 13. Completion Criteria

This document is ready to lock when:

- All three business journeys have been validated.
- Successful and unsuccessful paths are understood.
- Persona responsibilities and handoffs are clearly defined.
- Design-plane, runtime-plane and external system boundaries are consistent with the charter.
- Existing stage gates and decision rights are reflected accurately.
- PerformanceReport emission and evaluation align with UC-16.
- Existing use cases have been mapped to applicable journey steps.
- Missing capabilities and unresolved assumptions have been documented.
- The journeys collectively demonstrate the locked vision and business goals.
- No journey conflicts with the locked non-goals.

## 14. Position in the Overall Solution Definition

| Step | Deliverable | Status |
|---|---|---|
| 1 | Vision, Goals, KPIs and Non-goals | Locked |
| 2 | Personas & Jobs-to-be-Done | Final validation |
| 3 | End-to-End Business Journeys | Current draft |
| 4 | Business Capability Map | Next |
| 5 | Platform Responsibility Boundaries and Decision Rights | Pending |
| 6 | MVP Scope & Success Targets | Pending |
| 7 | Architecture Tenets | Pending |
| 8 | Logical Architecture | Pending |
| 9 | Physical Architecture | Pending |

Once these journeys are validated, derive the Business Capability Map from the activities, responsibilities, handoffs and exception paths identified in this document.

The Business Capability Map should describe what the platform needs to be capable of doing, without prematurely determining how those capabilities will be implemented.