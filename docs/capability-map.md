# Business Capability Map

**Status:** Draft — Pending review

**Prerequisites:**
- Vision, Goals, KPIs and Non-goals — Locked
- Personas & Jobs-to-be-Done — Locked
- End-to-End Business Journeys — Locked

## 1. Purpose

The Business Capability Map defines what the platform must be capable of doing to achieve its vision and business goals.

It establishes the connection between business objectives, user needs and business activities before introducing technical architecture.

| Deliverable | Question It Answers |
|---|---|
| Vision | Why are we building this? |
| Goals and KPIs | What outcomes do we want, and how do we measure them? |
| Personas | Who are we building for? |
| Jobs-to-be-Done | What are they trying to accomplish? |
| Business Journeys | How do they work together? |
| Business Capabilities | What must the platform be capable of doing? |
| Architecture | How will we enable those capabilities? |

A business capability describes what the platform must do, irrespective of how it is implemented.

A capability does not automatically translate into a separate agent, service, API, database or user interface.

## 2. Business Capability Map

The capabilities are organized into four core business areas aligned with the four business goals, supported by four cross-cutting capabilities.

```mermaid
flowchart TB
    V["Vision: From an idea to a proven business outcome"]

    V --> G1
    V --> G2
    V --> G3
    V --> G4

    subgraph G1["G1 - Build Faster"]
        BC01["BC01 - Initiative Management"]
        BC02["BC02 - Asset Discovery and Reuse"]
        BC03["BC03 - Solution Design"]
        BC04["BC04 - Implementation Handoff"]
    end

    subgraph G2["G2 - Decide Faster"]
        BC05["BC05 - Customer Signal Management"]
        BC06["BC06 - Marketing Decisioning"]
    end

    subgraph G3["G3 - Prove It Worked"]
        BC07["BC07 - Experiment and Measurement Design"]
        BC08["BC08 - Performance Feedback"]
        BC09["BC09 - Evidence Evaluation"]
    end

    subgraph G4["G4 - Learn From Results"]
        BC10["BC10 - Continuous Learning"]
        BC11["BC11 - Asset Lifecycle Management"]
    end

    subgraph Support["Cross-Cutting Capabilities"]
        BC12["BC12 - Governance and Decision Rights"]
        BC13["BC13 - Platform Administration and Operations"]
        BC14["BC14 - Integration and Information Exchange"]
        BC15["BC15 - Trust and Traceability"]
    end
```

The grouping identifies each capability's primary business purpose. A capability may contribute to multiple goals.

## 3. Capability Hierarchy

The map uses two levels.

| Level | Description | Example |
|---|---|---|
| Level 1 — Business Capability | A significant business ability. | Asset Discovery and Reuse |
| Level 2 — Sub-capability | A more specific ability within a business capability. | Asset Suitability Assessment |

Level 2 capabilities provide sufficient detail to understand business needs without prescribing implementation.

---

# 4. G1 — Build Faster

**Business objective:** Reduce unnecessary work and accelerate the journey from a marketing idea to an approved, ready-to-build design.

## BC01 — Initiative Management

**Purpose**

Capture marketing ideas and turn them into clearly defined business initiatives.

**Business question**

"What are we trying to achieve, and why is it worth pursuing?"

| ID | Sub-capability | Description |
|---|---|---|
| BC01.01 | Idea Capture | Capture the marketing opportunity and its business context. |
| BC01.02 | Business Objective Definition | Establish the desired business outcome and initial success expectations. |
| BC01.03 | Initiative Assessment | Evaluate the opportunity and determine whether it is worth pursuing. |
| BC01.04 | Initiative Progress Tracking | Track the initiative through its business lifecycle. |

**Primary personas:** P1 — Marketing Strategist, P2 — Marketing Business Owner.

**Expected outcome:** A clearly defined and prioritized marketing initiative.

## BC02 — Asset Discovery and Reuse

**Purpose**

Help marketing teams discover existing assets and determine whether they can be reused.

**Business question**

"Have we solved a similar problem before?"

| ID | Sub-capability | Description |
|---|---|---|
| BC02.01 | Asset Discovery | Discover relevant models, features, customer segments, signal definitions, rules and previous designs. |
| BC02.02 | Historical Evidence Discovery | Find past experiments, performance evidence and business learnings. |
| BC02.03 | Asset Suitability Assessment | Assess whether an existing asset is suitable for the current business context. |
| BC02.04 | Reuse Decision Support | Recommend whether to reuse, adapt or design something new. |

**Primary personas:** P3 — CI Analyst, P4 — Data Scientist.

**Expected outcome:** A documented and evidence-informed reuse decision.

**Boundary:** Existing assets must not be reused solely because they exist. Suitability, performance evidence and applicable restrictions must be considered.

## BC03 — Solution Design

**Purpose**

Translate a marketing initiative into a feasible, ready-to-build solution.

**Business question**

"What should we build, and how should it work?"

| ID | Sub-capability | Description |
|---|---|---|
| BC03.01 | Feasibility Assessment | Assess data availability, technical feasibility and business constraints. |
| BC03.02 | Model and Feature Design | Define proposed models, features and their intended behavior where applicable. |
| BC03.03 | Signal and Decision Logic Design | Define the meaning of customer signals, business rules and decision criteria. |
| BC03.04 | Design Validation | Evaluate the proposed design against business and technical requirements. |
| BC03.05 | Design Refinement | Revise the design based on feedback, evidence and identified gaps. |

**Primary persona:** P4 — Data Scientist.

**Expected outcome:** A validated solution design ready for applicable approvals.

**Boundary:** The platform designs models but does not train, deploy or operate client-owned models.

## BC04 — Implementation Handoff

**Purpose**

Enable external implementation teams to build the approved solution without unnecessary ambiguity or rework.

**Business question**

"Does the implementation team have everything it needs?"

| ID | Sub-capability | Description |
|---|---|---|
| BC04.01 | Blueprint Preparation | Consolidate the approved design and implementation requirements. |
| BC04.02 | Implementation Criteria Definition | Specify expected behavior, constraints and acceptance criteria. |
| BC04.03 | Handoff Coordination | Provide the approved blueprint to the appropriate implementation teams. |
| BC04.04 | Implementation Readiness Tracking | Capture applicable implementation status and readiness confirmations. |

**Primary personas:** P4 — Data Scientist, P6 — Client MLOps Engineer.

**Expected outcome:** A complete implementation handoff with clearly defined expectations.

**Boundary:** Model implementation and operations remain with client-owned systems.

### G1 — Capability Flow

```mermaid
flowchart LR
    A[BC01: Define Initiative] --> B[BC02: Discover Assets]
    B --> C{Suitable assets?}
    C -->|Yes| D[BC03: Reuse or Adapt Design]
    C -->|No| E[BC03: Create New Design]
    D --> F[BC12: Required Approvals]
    E --> F
    F --> G[BC04: Implementation Handoff]
    G --> H[Client Implementation]
```

---

# 5. G2 — Decide Faster

**Business objective:** Turn customer behavior into timely, consistent and actionable marketing decisions.

## BC05 — Customer Signal Management

**Purpose**

Recognize meaningful customer behavior and prepare the required business context for decision-making.

**Business question**

"What happened, and what does it mean for marketing?"

| ID | Sub-capability | Description |
|---|---|---|
| BC05.01 | Signal Definition Management | Maintain approved definitions of meaningful customer behavior. |
| BC05.02 | Customer Signal Intake | Receive relevant customer behavior signals from external systems. |
| BC05.03 | Signal Interpretation | Interpret incoming behavior according to approved signal definitions. |
| BC05.04 | Customer Context Enrichment | Obtain the customer and business context required for decision-making. |
| BC05.05 | Signal Exception Handling | Identify and handle invalid, incomplete or unprocessable signals according to approved policies. |

**Key personas:** P4 — Data Scientist, P7 — Marketing Operations, P8 — Platform Operator.

**Expected outcome:** A meaningful and sufficiently contextualized customer signal ready for evaluation.

**Boundary:** Data Scientists design signal definitions with applicable business and governance approvals. Platform Operators apply approved definitions but do not independently change their business meaning.

The CDP remains responsible for its existing customer data capabilities.

## BC06 — Marketing Decisioning

**Purpose**

Determine appropriate marketing decisions using approved business rules and applicable model outputs.

**Business question**

"What should we do in response to this customer behavior?"

| ID | Sub-capability | Description |
|---|---|---|
| BC06.01 | Eligibility Evaluation | Determine whether the customer or event is eligible for a marketing action. |
| BC06.02 | Approved Rule Evaluation | Apply approved business rules and decision criteria. |
| BC06.03 | Model Output Utilization | Use outputs from externally operated models where applicable. |
| BC06.04 | Decision Outcome Generation | Produce the appropriate marketing decision or no-action outcome. |
| BC06.05 | Decision Explanation | Provide the supporting rationale for the decision. |
| BC06.06 | Decision Handoff | Communicate actionable decisions to the appropriate downstream systems. |
| BC06.07 | Decision Exception Handling | Handle cases where a reliable decision cannot be produced, following approved policies. |

**Key personas:** P1 — Marketing Strategist, P4 — Data Scientist, P7 — Marketing Operations.

**Expected outcome:** A timely, explainable and actionable marketing decision.

**Boundary:** Runtime decisions follow approved rules. AI does not independently authorize consequential business actions. Marketing execution remains with the appropriate external marketing platforms.

### G2 — Capability Flow

```mermaid
flowchart LR
    A[Customer Behavior] --> B[BC05: Interpret Signal]
    B --> C[Enrich Customer Context]
    C --> D[BC06: Evaluate Eligibility and Rules]
    E[External Model Outputs] --> D
    D --> F{Decision Outcome}
    F -->|Action| G[Marketing Platform]
    F -->|No action| H[Record Outcome]
    F -->|Cannot decide| I[Approved Exception Handling]
```

---

# 6. G3 — Prove It Worked

**Business objective:** Establish credible evidence of whether marketing initiatives deliver their intended outcomes.

## BC07 — Experiment and Measurement Design

**Purpose**

Define how success will be measured before an initiative is launched.

**Business question**

"How will we know whether this initiative worked?"

| ID | Sub-capability | Description |
|---|---|---|
| BC07.01 | Success Metric Definition | Define measurable business and model performance metrics. |
| BC07.02 | Baseline Definition | Establish the reference point against which results will be compared. |
| BC07.03 | Experiment Design | Define an appropriate experimental or measurement approach. |
| BC07.04 | Evaluation Criteria Definition | Establish approved success thresholds and verdict criteria. |
| BC07.05 | Measurement Plan Validation | Assess whether the proposed approach can produce credible evidence. |

**Primary personas:** P4 — Data Scientist, P3 — CI Analyst, P2 — Marketing Business Owner.

**Expected outcome:** An approved measurement plan with clearly defined success criteria.

**Boundary:** The platform designs experiments and measurement approaches. This does not imply ownership of all external campaign execution or experimental infrastructure.

## BC08 — Performance Feedback

**Purpose**

Bring actual production performance back into the platform.

**Business question**

"What actually happened after we implemented the solution?"

| ID | Sub-capability | Description |
|---|---|---|
| BC08.01 | Performance Data Intake | Receive applicable campaign, model and business performance information. |
| BC08.02 | Performance Evidence Association | Associate performance with the corresponding initiative, design and experiment. |
| BC08.03 | PerformanceReport Generation | Produce a PerformanceReport through Intelligence. |
| BC08.04 | Performance Feedback Delivery | Make the PerformanceReport available to Model Studio for evaluation. |
| BC08.05 | Feedback Exception Handling | Identify missing, delayed, incomplete or invalid performance information. |

**Key personas:** P7 — Marketing Operations, P6 — Client MLOps Engineer, P8 — Platform Operator, P3 — CI Analyst.

**Expected outcome:** Traceable performance evidence available for evaluation.

**Boundary:** Intelligence emits the PerformanceReport. External systems provide applicable performance data. Model Studio consumes the report.

## BC09 — Evidence Evaluation

**Purpose**

Determine whether actual results satisfy approved success criteria.

**Business question**

"Did the initiative deliver the outcome we expected?"

| ID | Sub-capability | Description |
|---|---|---|
| BC09.01 | Evidence Sufficiency Assessment | Determine whether the available information is sufficient for evaluation. |
| BC09.02 | Performance Evaluation | Evaluate actual results against approved baselines, metrics and thresholds. |
| BC09.03 | Verdict Generation | Produce the applicable Promote, Iterate or Retire verdict using approved deterministic rules. |
| BC09.04 | Evidence Explanation | Explain the verdict, supporting evidence and relevant limitations. |
| BC09.05 | Inconclusive Evidence Handling | Identify situations where a reliable conclusion cannot be established. |

**Primary personas:** P3 — CI Analyst, P4 — Data Scientist, P2 — Marketing Business Owner.

**Expected outcome:** An evidence-based performance verdict with supporting rationale.

**Boundary:** Model Studio performs PerformanceReport evaluation in its in-flight evaluation stage. AI may explain results but does not independently determine numerical outcomes or verdicts.

An evidence-based verdict is not the same as an authorized operational action.

### G3 — Capability Flow

```mermaid
flowchart TB
    A["BC07: Define Success Criteria"]
    B[Client Systems: Actual Performance]
    C["BC08: Intelligence Emits PerformanceReport"]
    D["BC09: Model Studio Evaluates Evidence"]
    E{Evidence Sufficient?}
    F[Apply Approved Evaluation Rules]
    G[Promote / Iterate / Retire Verdict]
    H[Request Correction or Additional Evidence]

    B --> C
    C --> D
    A --> D
    D --> E
    E -->|Yes| F
    E -->|No| H
    F --> G
```

---

# 7. G4 — Learn From Results

**Business objective:** Make actual performance and previous learnings available to improve future initiatives.

## BC10 — Continuous Learning

**Purpose**

Transform actual results into reusable organizational knowledge.

**Business question**

"What have we learned that can help the next initiative?"

| ID | Sub-capability | Description |
|---|---|---|
| BC10.01 | Learning Capture | Capture findings from completed initiatives, experiments and unsuccessful outcomes. |
| BC10.02 | Learning Context Management | Associate learnings with the conditions under which they were observed. |
| BC10.03 | Historical Knowledge Preservation | Preserve relevant evidence and decision rationale. |
| BC10.04 | Learning-Based Recommendations | Use validated historical knowledge to inform future proposals and reuse decisions. |

**Primary personas:** P3 — CI Analyst, P1 — Marketing Strategist.

**Expected outcome:** Contextual, reusable knowledge that makes future initiatives better informed.

**Boundary:** Continuous learning means capturing and applying business knowledge. It does not imply autonomous model retraining or unrestricted self-modification.

## BC11 — Asset Lifecycle Management

**Purpose**

Ensure that existing assets remain appropriate, effective and suitable for future use.

**Business question**

"Should we continue using this asset, improve it or retire it?"

| ID | Sub-capability | Description |
|---|---|---|
| BC11.01 | Asset Effectiveness Tracking | Track available evidence about the effectiveness of existing assets. |
| BC11.02 | Lifecycle Recommendation | Translate performance verdicts and relevant context into proposed lifecycle actions. |
| BC11.03 | Lifecycle Decision Support | Support authorized decisions to promote, iterate or retire assets and initiatives. |
| BC11.04 | Lifecycle Status Management | Record authorized lifecycle changes and current suitability. |
| BC11.05 | Retirement Coordination | Communicate authorized retirement requirements to responsible platform and external teams. |

**Primary personas:** P2 — Marketing Business Owner, P3 — CI Analyst, P4 — Data Scientist.

**Expected outcome:** Existing assets have an evidence-informed lifecycle status that supports responsible reuse.

**Boundary:** Model Studio may track lifecycle status and support authorized lifecycle changes. Client MLOps and external platform owners remain responsible for implementing changes within their systems.

Retirement does not erase historical performance evidence.

### G4 — Capability Flow

```mermaid
flowchart TD
    A[BC09: Performance Verdict] --> B[BC11: Lifecycle Recommendation]
    B --> C[BC12: Authorized Human Decision]
    C --> D{Authorized Action}
    D -->|Promote| E[Continue or Consider Broader Reuse]
    D -->|Iterate| F[Return to Solution Design]
    D -->|Retire| G[Coordinate Retirement]
    D -->|No change authorized| H[Follow Existing Authorized Policies]

    E --> I[BC10: Capture Learnings]
    F --> I
    G --> I
    H --> I
    I --> J[BC02: Inform Future Discovery and Reuse]
```

---

# 8. Cross-Cutting Capabilities

These capabilities support the entire business lifecycle.

Their purpose is to protect business outcomes, maintain operational reliability and ensure that responsibilities remain clear.

## BC12 — Governance and Decision Rights

**Purpose**

Ensure proposals, approvals and consequential decisions follow established business and governance responsibilities.

**Business question**

"Who can decide what, and have the required reviews been completed?"

| ID | Sub-capability | Description |
|---|---|---|
| BC12.01 | Stage-Gate Management | Support required review and approval stages throughout the lifecycle. |
| BC12.02 | Governance Assessment | Evaluate applicable business, technical, security, privacy and compliance requirements. |
| BC12.03 | Decision Rights Management | Identify the appropriate authority for each type of decision. |
| BC12.04 | Approval and Rejection Recording | Capture approval decisions, conditions and requests for changes. |
| BC12.05 | Approval Boundary Management | Keep proposals, evaluations, approvals and authorized actions appropriately separated. |

**Key personas:** P2 — Marketing Business Owner, P5 — Governance Approver, designated technical and operational authorities.

**Expected outcome:** Clearly documented decisions and appropriate accountability.

**Boundary:** Governance protects the business goals rather than necessarily accelerating them. Self-declared approvals must not be represented as authenticated or enforceable authorization.

## BC13 — Platform Administration and Operations

**Purpose**

Maintain a reliable and appropriately configured platform.

**Business question**

"Is the platform operating correctly and within its approved configuration?"

| ID | Sub-capability | Description |
|---|---|---|
| BC13.01 | Tenant Administration | Manage applicable tenant settings and configuration boundaries. |
| BC13.02 | Approved Configuration Management | Apply and maintain authorized runtime and platform configurations. |
| BC13.03 | Operational Health Monitoring | Monitor platform health, processing and operational performance. |
| BC13.04 | Technical Exception Management | Investigate failures and integration exceptions. |
| BC13.05 | Operational Recovery | Restore normal operation using approved recovery procedures. |
| BC13.06 | Operational Change Coordination | Implement and track authorized operational changes. |

**Primary persona:** P8 — Platform Operator.

**Expected outcome:** Reliable, observable and consistently configured platform operations.

**Boundary:** Platform Operators do not independently redefine marketing strategies, signal definitions, decision rules or evaluation criteria.

## BC14 — Integration and Information Exchange

**Purpose**

Enable the platform to work with existing enterprise capabilities without duplicating them.

**Business question**

"How do we exchange the business information needed across systems?"

| ID | Sub-capability | Description |
|---|---|---|
| BC14.01 | Customer Data Exchange | Obtain applicable customer data and context from existing sources. |
| BC14.02 | Model Information Exchange | Exchange applicable model references, implementation information and model outputs. |
| BC14.03 | Marketing Decision Exchange | Communicate approved marketing decision outcomes to downstream systems. |
| BC14.04 | Performance Information Exchange | Exchange model, campaign and business performance information. |
| BC14.05 | Integration Exception Visibility | Make information exchange failures and limitations visible to responsible owners. |

**Key personas:** P6 — Client MLOps Engineer, P7 — Marketing Operations, P8 — Platform Operator.

**Expected outcome:** Coordinated information exchange across the platform and client-owned systems.

**Boundary:** Integration does not transfer ownership of external business capabilities to our platform.

The CDP, client MLOps and marketing platforms retain their existing responsibilities.

## BC15 — Trust and Traceability

**Purpose**

Make the platform's information, decisions, limitations and approval history transparent.

**Business question**

"Can we understand what happened, why it happened and what we can trust?"

| ID | Sub-capability | Description |
|---|---|---|
| BC15.01 | Information Provenance | Identify the origin and relevant context of information and evidence. |
| BC15.02 | Decision Traceability | Associate decisions with the applicable rules, evidence and design. |
| BC15.03 | Lifecycle Traceability | Connect initiatives, designs, implementation references, performance reports and verdicts. |
| BC15.04 | Approval History | Preserve relevant approval decisions and declared identities. |
| BC15.05 | Trust Limitation Disclosure | Clearly communicate limitations of identity verification, authorization and evidence. |
| BC15.06 | Identity and Access Governance | Support the required identity, access and tenant protection capabilities appropriate to the platform's security maturity. |

**Supporting personas:** All personas, with particular relevance to Governance Approvers and Platform Operators.

**Expected outcome:** Transparent and traceable business and operational activity.

**Boundary:** Do not claim authenticated identities, enforceable access controls or tamper-proof audit records unless those capabilities actually exist.

This capability area describes required trust capabilities and their intended outcomes, not the current implementation status.

---

# 9. Capability Relationships

Although the capabilities are grouped by business goal, they work together across the lifecycle.

```mermaid
flowchart TD
    A[BC01: Initiative Management]
    B[BC02: Discovery and Reuse]
    C[BC03: Solution Design]
    D[BC07: Experiment Design]
    E[BC12: Governance and Decision Rights]
    F[BC04: Implementation Handoff]
    G[External Implementation]
    H[BC05: Customer Signal Management]
    I[BC06: Marketing Decisioning]
    J[External Marketing Execution]
    K[BC08: Performance Feedback]
    L[BC09: Evidence Evaluation]
    M[BC11: Asset Lifecycle Management]
    N[BC10: Continuous Learning]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
    I --> J
    J --> K
    K --> L
    L --> M
    M --> N
    N --> B

    O[BC13: Platform Operations] -.-> H
    O -.-> I
    O -.-> K

    P[BC14: Information Exchange] -.-> G
    P -.-> J
    P -.-> K

    Q[BC15: Trust and Traceability] -.-> E
    Q -.-> I
    Q -.-> L
```

The diagram illustrates capability relationships, not a mandatory execution sequence or a technical architecture.

Governance, integration, operations and traceability apply wherever required throughout the lifecycle.

---

# 10. Preliminary Capability-to-Plane Mapping

The following mapping reflects the established Model Studio and Intelligence boundaries.

This is a preliminary business responsibility view. Detailed ownership and decision rights will be finalized in the next deliverable.

| Capability | Model Studio — Design Plane | Intelligence — Runtime Plane | External Systems |
|---|---|---|---|
| BC01 — Initiative Management | Primary | — | — |
| BC02 — Asset Discovery and Reuse | Primary | Supporting evidence | Asset information sources |
| BC03 — Solution Design | Primary | — | Feasibility information |
| BC04 — Implementation Handoff | Blueprint and handoff | — | Implementation |
| BC05 — Customer Signal Management | Signal definition design | Signal processing | Customer data and events |
| BC06 — Marketing Decisioning | Rule design and approval preparation | Decision evaluation | Model outputs and marketing activation |
| BC07 — Experiment and Measurement Design | Primary | Approved runtime measurement support | Experiment execution, where applicable |
| BC08 — Performance Feedback | Report consumption | PerformanceReport emission | Actual performance data |
| BC09 — Evidence Evaluation | Primary | — | Supporting evidence |
| BC10 — Continuous Learning | Primary | Supporting operational evidence | Supporting historical information |
| BC11 — Asset Lifecycle Management | Lifecycle status and decision support | Authorized runtime changes | Authorized external changes |
| BC12 — Governance and Decision Rights | Design and business governance support | Respect approved runtime boundaries | Applicable external approvals |
| BC13 — Platform Administration and Operations | Design-plane operations | Runtime-plane operations | External operational coordination |
| BC14 — Integration and Information Exchange | Design-related exchanges | Runtime-related exchanges | Source and destination systems |
| BC15 — Trust and Traceability | Applicable design and approval records | Applicable runtime decision records | Applicable external evidence |

Human decision authorities remain accountable for approvals and consequential business decisions.

The presence of a capability within a plane does not imply that a particular service, agent or component must be created.

---

# 11. Capability-to-Persona and Jobs-to-be-Done Mapping

Each capability must support a validated user need or a necessary cross-cutting responsibility.

| Capability | Key Personas | Related Job IDs |
|---|---|---|
| BC01 — Initiative Management | P1, P2 | P1-J1, P1-J3, P2-J1, P2-J2 |
| BC02 — Asset Discovery and Reuse | P1, P3, P4 | P1-J2, P3-J2, P4-J1 |
| BC03 — Solution Design | P4 | P4-J1, P4-J2 |
| BC04 — Implementation Handoff | P4, P6 | P4-J2, P6-J1 |
| BC05 — Customer Signal Management | P3, P4, P8 | P3-J1, P4-J2, P8-J1 |
| BC06 — Marketing Decisioning | P4, P7 | P4-J2, P7-J1, P7-J2 |
| BC07 — Experiment and Measurement Design | P2, P4 | P2-J2, P4-J3 |
| BC08 — Performance Feedback | P3, P6, P7 | P3-J3, P6-J3, P7-J3 |
| BC09 — Evidence Evaluation | P2, P3, P4 | P2-J3, P3-J3, P4-J3 |
| BC10 — Continuous Learning | P1, P3 | P1-J2, P3-J3 |
| BC11 — Asset Lifecycle Management | P2, P3, P4 | P2-J3, P3-J3, P4-J1 |
| BC12 — Governance and Decision Rights | P2, P5 | P2-J2, P2-J3, P5-J1, P5-J2, P5-J3 |
| BC13 — Platform Administration and Operations | P8 | P8-J1, P8-J2, P8-J3 |
| BC14 — Integration and Information Exchange | P6, P7, P8 | P6-J1, P6-J3, P7-J1, P8-J2, P8-J3 |
| BC15 — Trust and Traceability | P5, P7, P8 | P5-J1, P5-J3, P7-J2, P8-J2 |

P6-J2, which covers model training, deployment, monitoring and maintenance, remains an external client responsibility rather than a capability delivered by our platform.

These are key traceability relationships, not exhaustive mappings of every supporting persona.

---

# 12. Capability-to-Business-Journey Mapping

| Capability | BJ-01 New Initiative | BJ-02 Reuse-First | BJ-03 Underperforming |
|---|---|---|---|
| BC01 — Initiative Management | Core | Core | Conditional |
| BC02 — Asset Discovery and Reuse | Core | Core | Supporting |
| BC03 — Solution Design | Core | Conditional | Conditional |
| BC04 — Implementation Handoff | Core | Conditional | Conditional |
| BC05 — Customer Signal Management | Core | Core | Supporting |
| BC06 — Marketing Decisioning | Core | Core | Supporting |
| BC07 — Experiment and Measurement Design | Core | Core | Conditional |
| BC08 — Performance Feedback | Core | Core | Core |
| BC09 — Evidence Evaluation | Core | Core | Core |
| BC10 — Continuous Learning | Core | Core | Core |
| BC11 — Asset Lifecycle Management | Supporting | Supporting | Core |
| BC12 — Governance and Decision Rights | Cross-cutting | Cross-cutting | Cross-cutting |
| BC13 — Platform Administration and Operations | Cross-cutting | Cross-cutting | Cross-cutting |
| BC14 — Integration and Information Exchange | Cross-cutting | Cross-cutting | Cross-cutting |
| BC15 — Trust and Traceability | Cross-cutting | Cross-cutting | Cross-cutting |

**Legend**

- Core: Directly required to achieve the journey's intended outcome.
- Conditional: Required when applicable to the selected path or solution.
- Supporting: Enables or informs the journey.
- Cross-cutting: Applies wherever required throughout the journey.

A capability being classified as core does not mean that every journey must exercise every sub-capability.

---

# 13. Capability-to-KPI Alignment

The existing locked KPIs remain the primary measures of business success.

| Goal | Primary KPI | Capabilities That Contribute |
|---|---|---|
| G1 — Build Faster | Time from idea to approved, ready-to-build design. | BC01, BC02, BC03, BC07, BC12 |
| G2 — Decide Faster | Time from customer behavior to an actionable marketing decision. | BC05, BC06, BC13, BC14 |
| G3 — Prove It Worked | Percentage of completed initiatives supported by credible evidence. | BC07, BC08, BC09, BC12, BC15 |
| G4 — Learn From Results | Percentage of new initiatives leveraging past learnings. | BC02, BC10, BC11 |

Supporting KPIs from the locked charter remain applicable.

Implementation handoff, governance, integration, operations and trust may also require supporting operational measures to ensure business outcomes are achieved responsibly.

Do not introduce arbitrary numerical targets before establishing baselines.

---

# 14. Alignment With Locked Non-Goals

| Non-Goal | Capability Boundary |
|---|---|
| We don't train or operate models. | BC03 designs models and BC04 prepares implementation handoffs. Client MLOps owns model implementation and operations. |
| We don't replace the CDP. | BC05 and BC14 obtain relevant customer information without duplicating existing CDP responsibilities. |
| AI never makes the final call. | BC06 and BC09 apply approved decision and evaluation rules. BC12 preserves human decision authority. |
| We don't fake trust. | BC12 and BC15 distinguish self-declared approvals from authenticated approvals and actual authorization capabilities. |

Capabilities must not be expanded in ways that conflict with the locked non-goals.

---

# 15. Important Capability Distinctions

The following capabilities are related but must not be conflated.

| Capability A | Capability B | Key Distinction |
|---|---|---|
| Initiative Management | Solution Design | Define the business problem versus define the solution. |
| Asset Discovery and Reuse | Continuous Learning | Discover existing knowledge versus create new knowledge from results. |
| Solution Design | Implementation Handoff | Design the solution versus prepare it for external implementation. |
| Customer Signal Management | Marketing Decisioning | Understand what happened versus determine what action should follow. |
| Experiment Design | Evidence Evaluation | Define how success will be measured versus determine whether success was achieved. |
| Performance Feedback | Evidence Evaluation | Collect actual performance versus evaluate the evidence. |
| Evidence Evaluation | Asset Lifecycle Management | Produce a verdict versus support an authorized lifecycle action. |
| Governance and Decision Rights | Trust and Traceability | Establish decision authority versus preserve visibility into decisions and their supporting information. |
| Platform Operations | Business Logic Design | Operate approved configurations versus define the business meaning of those configurations. |
| Integration | External Capability Ownership | Exchange information versus take responsibility for the external system's business functions. |

These are business responsibility distinctions. They do not require physically separate services or components.

---

# 16. Capabilities Outside Our Platform

Some capabilities are necessary to complete the business journey but intentionally remain outside the platform.

| External Capability | Responsible Party |
|---|---|
| Model training | Client MLOps |
| Model deployment and serving | Client MLOps |
| Model monitoring and retraining | Client MLOps |
| Customer data management | CDP and applicable enterprise systems |
| Customer profile and identity resolution | Existing CDP and enterprise identity capabilities |
| Campaign execution and message delivery | Marketing platforms |
| External campaign and model performance data production | Applicable client systems |
| Business investment decisions | Authorized business owners |
| Governance and compliance approval decisions | Authorized human approvers |

The platform may assist these activities, exchange information or track outcomes without assuming ownership of their execution.

---

# 17. Validation Against Existing Use Cases

Validate the proposed capability map against UC-01–16, existing ADRs and the locked deliverables.

For each existing use case, identify:

- Associated Level 1 and Level 2 capabilities.
- Personas and jobs-to-be-done supported.
- Business journeys supported.
- Business goals supported.
- Design-plane, runtime-plane or external ownership.
- Applicable non-goals and responsibility boundaries.

Identify the following gaps:

- Capabilities without a corresponding validated business need.
- Existing use cases not represented in the capability map.
- Overlapping capability definitions.
- Capabilities incorrectly assigned to our platform instead of external systems.
- Missing operational, governance or exception-handling capabilities.
- Proposed capabilities not yet supported by existing implementation.

Distinguish between a required business capability, an existing implementation and a future requirement.

Do not interpret an unimplemented capability as an automatic requirement to include it in the MVP.

---

# 18. Validation Questions

| ID | Area | Question |
|---|---|---|
| BC-V01 | Capability Coverage | Do the proposed capabilities support all eight personas and three business journeys? |
| BC-V02 | Capability Granularity | Are any capabilities unnecessarily broad, narrow or overlapping? |
| BC-V03 | Existing Use Cases | Do UC-01–16 map to the proposed capabilities without gaps or contradictions? |
| BC-V04 | Signal Ownership | Are signal definition design, approval and runtime operation clearly separated? |
| BC-V05 | Runtime Decisioning | Do decisioning capabilities align with Intelligence's established responsibilities? |
| BC-V06 | Experiment Ownership | Which experiment and measurement activities belong to our platform versus external systems? |
| BC-V07 | Performance Feedback | Do BC08 and BC09 align with UC-16 and the existing PerformanceReport contract? |
| BC-V08 | Lifecycle Authority | Are verdict generation, human authorization and operational execution separated? |
| BC-V09 | Trust Maturity | Which identity, access, approval and traceability capabilities exist today, and which remain future requirements? |
| BC-V10 | Tenant Operations | Which administration responsibilities belong to our platform team versus client administrators? |
| BC-V11 | External Boundaries | Are CDP, MLOps and marketing execution responsibilities consistently respected? |
| BC-V12 | Capability Maturity | Which capabilities are implemented, partially implemented, planned or unsupported? |

---

# 19. Completion Criteria

The Business Capability Map is ready to lock when:

- The proposed Level 1 and Level 2 capabilities have been reviewed.
- Every capability has a clear business purpose.
- Capabilities can be traced to locked business goals, jobs-to-be-done, business journeys or necessary cross-cutting responsibilities.
- All existing use cases have been mapped to applicable capabilities.
- Capability overlaps and missing capabilities have been identified.
- Model Studio, Intelligence and external system boundaries are respected.
- Human decision authority remains explicit.
- Current implementation and future requirements are clearly distinguished.
- No capability conflicts with the locked non-goals.
- Outstanding ownership questions are documented for the next deliverable.

The capability map defines what the platform needs to be capable of doing. It does not establish MVP scope or prescribe technical implementation.

## 20. Position in the Overall Solution Definition

| Step | Deliverable | Status |
|---|---|---|
| 1 | Vision, Goals, KPIs and Non-goals | Locked |
| 2 | Personas & Jobs-to-be-Done | Locked |
| 3 | End-to-End Business Journeys | Locked |
| 4 | Business Capability Map | Current draft |
| 5 | Platform Responsibility Boundaries and Decision Rights | Next |
| 6 | MVP Scope & Success Targets | Pending |
| 7 | Architecture Tenets | Pending |
| 8 | Logical Architecture | Pending |
| 9 | Physical Architecture | Pending |

Once the Business Capability Map is validated and locked, proceed to Platform Responsibility Boundaries and Decision Rights.

The next deliverable will establish which capabilities and responsibilities belong to Model Studio, Intelligence, client MLOps, CDP, marketing platforms and authorized human decision-makers.