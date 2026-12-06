# Personas & Jobs-to-be-Done

**Status:** Locked — pending stakeholder validation of V1–V13.
**Revision:** Final.

## 1. Purpose

This document defines who the Aurora platform serves, what each person is trying
to get done, where each person's responsibility starts and stops, and how each
persona contributes to the charter goals ([G1–G4](charter.md#goals)).

It is the reference for:

- deciding which persona a capability serves and which goal it advances;
- separating people who **define intent**, **author designs**, **approve**,
  **operate**, and **execute**, so that accountability is never blurred;
- keeping the platform inside its [non-goals](charter.md#non-goals): we do not
  train or operate models, replace the CDP, let AI make the final call, or fake
  trust.

Personas describe responsibilities, not job titles. One person may hold more
than one persona in a small team, but the responsibilities and decision rights
remain distinct. Examples use the fictional Aurora Hotels business.

## 2. Persona summary

| ID | Persona | One-line purpose | Primary goals | Supporting goals |
| --- | --- | --- | --- | --- |
| P1 | Marketing Strategist | Turns a business opportunity into a clear marketing idea and intent | G1, G3 | G2, G4 |
| P2 | Marketing Business Owner | Owns the business outcome and approves strategies, rules, and verdicts | G3, G4 | G1, G2 |
| P3 | CI Analyst | Turns data and past results into insight, reuse options, and evidence | G1, G3, G4 | G2 |
| P4 | Data Scientist | Authors governed, ready-to-build designs: targeting, features, signals, experiments | G1, G3 | G2, G4 |
| P5 | Governance Approver | Protects customers, compliance, and policy across the lifecycle | — | G3 |
| P6 | Client MLOps Engineer | Trains, deploys, monitors, and retrains models from approved designs | G2 | G1, G3 |
| P7 | Marketing Operations | Configures and runs consent-enforced activation and live experiments | G2 | G3 |
| P8 | Platform Operator / Administrator | Operates the platform and applies approved configuration; never authors business definitions | — | G2 |

## 3. Persona profiles

### P1 — Marketing Strategist

**Purpose:** Turn a business opportunity into a clear marketing idea with a
stated intent, audience, and hypothesis.

**Example:** A strategist at Aurora Hotels wants to re-engage loyalty members
who browsed suites but did not book within seven days.

**Current problems:**

- Ideas start from a blank page; existing segments, rules, and past experiments
  are hard to find.
- It takes weeks for an idea to become something a technical team can build.
- Success is often defined after launch, so results are argued about rather
  than proven.

**Jobs-to-be-done:**

| ID | When… | I want to… | So that… |
| --- | --- | --- | --- |
| P1-J1 | I have a new marketing idea | capture the intent, audience, and hypothesis in a structured way | the team can start designing without rework |
| P1-J2 | I am shaping an idea | see what similar initiatives already exist and how they performed | I build on what worked instead of starting from scratch |
| P1-J3 | I am preparing to launch | agree what success looks like with the Business Owner before launch | results can be judged against an agreed baseline |
| P1-J4 | an initiative completes | see the verdict and the evidence behind it | my next idea starts smarter |

**Expected outcome:** Ideas reach an approved, ready-to-build design faster,
with success criteria agreed before launch.

**Responsibility boundaries:**

- **Owns:** marketing intent, audience hypothesis, proposed success measures.
- **Does not own:** approval of strategies or business rules (P2), technical
  design authoring (P4), or verdict authorization (P2).

**Goals:** Primary G1, G3 · Supporting G2, G4.

### P2 — Marketing Business Owner

**Purpose:** Own the business outcome of marketing initiatives and approve the
strategies, business rules, success metrics, and verdicts that commit the
business.

**Example:** The Director of Loyalty Marketing at Aurora Hotels is accountable
for member retention revenue and signs off on re-engagement strategies.

**Current problems:**

- Approves initiatives without a clear, agreed definition of success.
- Receives activity reports rather than credible evidence of business outcomes.
- Underperforming campaigns and models linger because no one formally decides
  to iterate or retire them.

**Jobs-to-be-done:**

| ID | When… | I want to… | So that… |
| --- | --- | --- | --- |
| P2-J1 | a new initiative is proposed | approve the strategy, success metrics, and baseline before launch | the business is committed only to measurable work |
| P2-J2 | business rules or decision policy change | approve the rules that will drive automated actions within defined limits | automated actions stay within limits I am accountable for |
| P2-J3 | a design is ready for handoff | confirm it serves the agreed business intent | we build the right thing |
| P2-J4 | a verdict (Promote / Iterate / Retire) is produced | review the evidence and authorize the verdict | consequential actions have accountable human approval |
| P2-J5 | I review the portfolio | see which initiatives proved value and which did not | investment goes to what works |

**Expected outcome:** Every completed initiative has credible evidence and an
authorized verdict; investment follows proven value.

**Responsibility boundaries:**

- **Owns:** business outcome accountability, approval of strategies and business
  rules, authorization of verdicts.
- **Does not own:** authoring designs (P4), compliance review (P5), or platform
  configuration (P8).

**Goals:** Primary G3, G4 · Supporting G1, G2.

### P3 — CI Analyst (Customer Intelligence Analyst)

**Purpose:** Turn customer data, existing assets, and past results into insight,
reuse recommendations, and evidence the business can trust.

**Example:** An analyst at Aurora Hotels finds that an existing booking-intent
signal and a past suite-upgrade experiment already cover most of a new idea.

**Current problems:**

- Spends most of the time locating existing models, segments, rules, and
  experiments across systems.
- Past results are not captured in a reusable form.
- Evidence is assembled manually and inconsistently for each review.

**Jobs-to-be-done:**

| ID | When… | I want to… | So that… |
| --- | --- | --- | --- |
| P3-J1 | a new idea arrives | discover existing models, segments, rules, and past experiments | relevant assets are reused (G1) |
| P3-J2 | reuse options exist | compare fit and gaps against the new requirement | the team makes an evidence-based reuse decision |
| P3-J3 | success is being defined | propose measurable metrics and baselines | outcomes can be proven later (G3) |
| P3-J4 | a PerformanceReport arrives | review the evidence and the summarized findings | the verdict rests on credible evidence |
| P3-J5 | an initiative completes | make its learnings discoverable for future initiatives | the next idea starts smarter (G4) |

**Expected outcome:** More designs reuse existing assets; every completed
initiative leaves reusable evidence.

**Responsibility boundaries:**

- **Owns:** insight, reuse recommendations, metric and baseline proposals,
  evidence review.
- **Does not own:** authoring the technical design (P4), approving business
  rules or verdicts (P2).

**Goals:** Primary G1, G3, G4 · Supporting G2.

### P4 — Data Scientist

**Purpose:** Author governed, ready-to-build designs — targeting, labels,
features, signal definitions, and experiment designs — grounded in evidence.

**Example:** A data scientist designs the target population, label, features,
and holdout experiment for the suite re-engagement initiative.

**Current problems:**

- Rebuilds features and models that already exist elsewhere.
- Discovers data gaps or leakage late in development.
- Design decisions and assumptions are not recorded with the design.

**Jobs-to-be-done:**

| ID | When… | I want to… | So that… |
| --- | --- | --- | --- |
| P4-J1 | a requirement is approved | check data feasibility before designing | gaps are found before build, not after |
| P4-J2 | designing | reuse or adapt existing features, signals, and implementations | designs are ready faster (G1) |
| P4-J3 | defining runtime behavior | author signal definitions from the agreed intent and insight | runtime decisions use governed definitions (G2) |
| P4-J4 | defining measurement | design an experiment with variants, sample-size assumptions, and a decision rule | results can be attributed (G3) |
| P4-J5 | a design is approved | hand off an immutable, versioned design package | client MLOps builds exactly what was approved |

**Expected outcome:** Ready-to-build designs with recorded evidence, assumptions,
and experiment definitions.

**Responsibility boundaries:**

- **Owns:** technical design authoring, including signal definitions.
- **Does not own:** business approval (P2), compliance review (P5), training and
  operating models (P6), applying configuration to the runtime (P8).

**Goals:** Primary G1, G3 · Supporting G2, G4.

### P5 — Governance Approver

**Purpose:** Protect customers, compliance, and policy across the lifecycle by
reviewing designs, rules, and data use before they take effect.

**Example:** A privacy and model-risk reviewer at Aurora Hotels checks that the
re-engagement design uses only consented data and permitted attributes.

**Current problems:**

- Reviews happen late, under deadline pressure, with incomplete evidence.
- Cannot reconstruct who approved what, based on which version.
- Self-declared approvals are treated as if they were authenticated.

**Jobs-to-be-done:**

| ID | When… | I want to… | So that… |
| --- | --- | --- | --- |
| P5-J1 | a design or rule is submitted | review the evidence, data use, and consent basis | only compliant designs proceed |
| P5-J2 | auditing a decision | reconstruct the exact version, evidence, and approver | accountability is provable |
| P5-J3 | approval mechanisms are limited | see clearly when an approval is unauthenticated | the platform does not fake trust |

**Expected outcome:** Compliant designs and rules, with an auditable decision
history and honest disclosure of approval limitations.

**Responsibility boundaries:**

- **Owns:** compliance, privacy, and policy review; the right to block.
- **Does not own:** business outcome or verdict authorization (P2), design
  authoring (P4).

**Goals:** Supporting G3 only. P5 is a **cross-cutting protector**: it does not
own a goal, but no goal may be achieved at the expense of what P5 protects.

### P6 — Client MLOps Engineer

**Purpose:** Train, deploy, monitor, and retrain models from approved design
packages, inside the client's own MLOps environment.

**Example:** The Aurora Hotels MLOps engineer receives the approved design
package, trains the model, and registers evaluated weights with the runtime.

**Current problems:**

- Receives ambiguous requirements that change after build starts.
- Cannot tell which approved design a model is meant to implement.

**Jobs-to-be-done:**

| ID | When… | I want to… | So that… |
| --- | --- | --- | --- |
| P6-J1 | a design is handed off | receive an immutable, versioned, content-hashed package | I build exactly what was approved |
| P6-J2 | a model is trained | supply weights and evaluation evidence to the runtime | the candidate can be tested and deployed |
| P6-J3 | a model is in production | own monitoring, retraining, and rollback | operational responsibility stays with MLOps |

**Expected outcome:** Models built faithfully from approved designs, with a
clear handoff and traceable lineage.

**Responsibility boundaries:**

- **Owns:** training, deployment, monitoring, retraining, rollback.
- **Does not own:** design authoring (P4), business approval (P2). The Aurora
  platform does not train or operate models (charter non-goal).

**Goals:** Primary G2 · Supporting G1, G3.

### P7 — Marketing Operations

**Purpose:** Configure and run consent-enforced activation and live experiments
in the client's marketing channels.

**Example:** A marketing operations specialist configures the email and
on-site channels that deliver the re-engagement offer and monitors delivery.

**Current problems:**

- Manually moves audiences and decisions between systems.
- Cannot see why a customer received, or did not receive, an action.
- Experiment assignment and exposure tracking are inconsistent across channels.

**Jobs-to-be-done:**

| ID | When… | I want to… | So that… |
| --- | --- | --- | --- |
| P7-J1 | a decision is approved | activate it through the right channel with consent enforced | customers receive timely, permitted actions (G2) |
| P7-J2 | an experiment is live | confirm assignment, exposure, and guardrails are working | results are trustworthy (G3) |
| P7-J3 | an activation fails | see the attempt, reason, and outcome | I can resolve delivery issues quickly |

**Expected outcome:** Approved decisions reach customers on time, with consent
enforced and experiments running cleanly.

**Responsibility boundaries:**

- **Owns:** channel configuration, campaign execution, activation monitoring.
- **Does not own:** business rules (P2), platform infrastructure and access (P8),
  the CDP (client system of record).

**Goals:** Primary G2 · Supporting G3.

### P8 — Platform Operator / Administrator

**Purpose:** Operate the Aurora platform — environments, tenants, access,
health — and apply approved configuration. Never authors business definitions.

**Example:** The platform administrator applies an approved signal definition
version to the Aurora Hotels runtime and monitors platform health.

**Current problems:**

- Receives configuration changes without clear approval provenance.
- Is pressured to make business definition changes directly in production.

**Jobs-to-be-done:**

| ID | When… | I want to… | So that… |
| --- | --- | --- | --- |
| P8-J1 | a configuration is approved | apply exactly the approved version | runtime behavior matches what the business approved |
| P8-J2 | operating the platform | manage tenants, access, and health | the platform is available and secure |
| P8-J3 | asked to change a business definition | route the request back to its author and approver | operators never author business logic |

**Expected outcome:** A reliable platform where every runtime configuration
traces to an approved definition.

**Responsibility boundaries:**

- **Owns:** platform operations, tenant and access administration, applying
  approved configuration.
- **Does not own:** authoring or approving signal definitions, business rules,
  or designs.

**Goals:** Supporting G2.

## 4. Persona distinctions

### Marketing Strategist (P1) vs. Marketing Business Owner (P2)

| Dimension | Marketing Strategist (P1) | Marketing Business Owner (P2) |
| --- | --- | --- |
| Core question | "What should we try?" | "Is this worth committing the business to, and did it work?" |
| Owns | Marketing intent and hypothesis | Business outcome and accountability |
| Decides | What to propose | What to approve and which verdict to authorize |
| Typical artifact | Initiative brief | Approval, success criteria sign-off, verdict authorization |
| Goal emphasis | G1 (build faster) | G3, G4 (prove and learn) |

### CI Analyst (P3) vs. Data Scientist (P4)

| Dimension | CI Analyst (P3) | Data Scientist (P4) |
| --- | --- | --- |
| Core question | "What do we already know, and what does the evidence say?" | "How do we build this correctly?" |
| Owns | Insight, reuse recommendation, evidence review | Technical design authoring |
| Works with | Existing assets, past results, performance evidence | Data feasibility, targeting, features, signals, experiments |
| Typical artifact | Reuse recommendation, metric/baseline proposal, evidence summary | Design package, signal definition, experiment design |
| Goal emphasis | G1, G3, G4 | G1, G3 |

### Marketing Operations (P7) vs. Platform Operator (P8)

| Dimension | Marketing Operations (P7) | Platform Operator (P8) |
| --- | --- | --- |
| Core question | "Is the campaign reaching the right customers correctly?" | "Is the platform healthy and configured as approved?" |
| Owns | Channels, campaign execution, activation monitoring | Environments, tenants, access, applying approved configuration |
| Changes | Campaign and channel settings within approved rules | Platform configuration, only from approved versions |
| Never | Changes business rules | Authors business definitions |
| Goal emphasis | G2, G3 | G2 |

## 5. End-to-end journey

The journey runs across both planes. Steps 9–12 form the plane-separated
feedback loop.

| Step | What happens | Persona(s) | Plane | Goal |
| --- | --- | --- | --- | --- |
| 1 | Capture the marketing idea: intent, audience, hypothesis | P1 | Model Studio (design) | G1 |
| 2 | Agree success metrics and baselines before launch | P2 with P3 | Model Studio (design) | G3 |
| 3 | Discover existing models, segments, rules, and past experiments; recommend reuse | P3 | Model Studio (design) | G1, G4 |
| 4 | Check feasibility and author the design: targeting, features, signals, experiment | P4 | Model Studio (design) | G1, G3 |
| 5 | Review compliance and approve the design for handoff | P5, P2 | Model Studio (design) | G1, G3 |
| 6 | Train, evaluate, and deploy the model from the handed-off package | P6 | Client MLOps (outside the platform) | G2 |
| 7 | Apply approved signal and decision configuration; configure channels | P8, P7 | Intelligence (runtime) | G2 |
| 8 | Compute signals, make decisions, activate with consent, run guarded experiments | P7 monitors | Intelligence (runtime) | G2, G3 |
| 9 | **Intelligence runtime plane emits a PerformanceReport** for the deployed candidate | System (P7, P6 informed) | Intelligence (runtime) | G3 |
| 10 | **Model Studio design plane evaluates the evidence via deterministic rules**, producing a Promote / Iterate / Retire verdict; an agent summarizes the evidence | System (P3 reviews) | Model Studio (design) | G3, G4 |
| 11 | **Business Owner authorizes the verdict** | P2 | Model Studio (design) | G3, G4 |
| 12 | **Analyst and Strategist reuse the learnings** in new initiatives | P3, P1 | Model Studio (design) | G4, G1 |

### Verdicts

| Verdict | Meaning | Typical condition | Consequence after authorization |
| --- | --- | --- | --- |
| Promote | The initiative delivered credible, agreed value | Agreed success metrics met against baseline with sufficient evidence | Asset is marked as proven and ranked higher for reuse |
| Iterate | Promising but not yet proven, or partially successful | Mixed results, insufficient sample, or a fixable gap | A new iteration starts with the evidence attached |
| Retire | No longer delivers value | Agreed metrics not met, or value has decayed | Asset is withdrawn from active use; learnings are retained |

Verdicts are determined by approved deterministic rules and thresholds. AI may
summarize evidence but never decides the verdict.

### Responsibility boundary

> Intelligence emits performance evidence. Model Studio evaluates that evidence
> and determines the verdict. Authorized humans retain accountability for
> consequential actions.

## 6. Persona-to-goal contribution matrix

| Persona | G1 Build faster | G2 Decide faster | G3 Prove it worked | G4 Learn from results |
| --- | --- | --- | --- | --- |
| P1 Marketing Strategist | Primary | Supporting | Primary | Supporting |
| P2 Marketing Business Owner | Supporting | Supporting | Primary | Primary |
| P3 CI Analyst | Primary | Supporting | Primary | Primary |
| P4 Data Scientist | Primary | Supporting | Primary | Supporting |
| P5 Governance Approver | — | — | Supporting | — |
| P6 Client MLOps Engineer | Supporting | Primary | Supporting | — |
| P7 Marketing Operations | — | Primary | Supporting | — |
| P8 Platform Operator / Administrator | — | Supporting | — | — |

P5 is a cross-cutting protector: it supports G3 by ensuring evidence and
approvals are trustworthy, and constrains every goal by policy and compliance.

## 7. Persona classification

| Persona | Classification | Primary plane | Relationship to platform |
| --- | --- | --- | --- |
| P1 Marketing Strategist | Business — intent | Design | Direct user |
| P2 Marketing Business Owner | Business — accountability | Design | Direct user (approver) |
| P3 CI Analyst | Insight and evidence | Design | Direct user |
| P4 Data Scientist | Design authoring | Design | Direct user |
| P5 Governance Approver | Cross-cutting protector | Both | Direct user (reviewer) |
| P6 Client MLOps Engineer | External execution | Outside the platform | Receives handoff; supplies weights |
| P7 Marketing Operations | Runtime execution | Runtime | Direct user |
| P8 Platform Operator / Administrator | Platform operations | Both | Direct user (operator) |

## 8. Preliminary decision rights

Legend: **D** decides / authors · **A** approves · **R** reviews (may block) ·
**C** consulted · **E** executes / applies · **I** informed.

| Decision | P1 | P2 | P3 | P4 | P5 | P6 | P7 | P8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Marketing intent and hypothesis | D | A | C | C | — | — | I | — |
| Success metrics and baseline | C | A | D | C | I | — | I | — |
| Reuse decision | C | I | D | C | — | — | — | — |
| Technical design (targeting, features, experiment) | C | I | C | D | R | C | — | — |
| Business rules and decision policy | C | A | C | D | R | — | C | E |
| Design handoff approval | I | A | C | D | R | I | — | — |
| Model training, deployment, retraining | — | I | — | C | — | D | — | — |
| Campaign activation | C | I | — | — | — | — | D | C |
| Verdict (Promote / Iterate / Retire) | I | A | R | C | I | I | I | — |
| Platform access and tenants | — | — | — | — | C | — | — | D |

### Signal definition ownership

| Step | Persona | Responsibility |
| --- | --- | --- |
| 1 | Marketing Strategist (P1) | Defines the intent the signal must serve |
| 2 | CI Analyst (P3) | Provides the insight: which behavior indicates the intent |
| 3 | Data Scientist (P4) | Authors the signal definition |
| 4 | Marketing Business Owner (P2) | Approves the signal definition for business use |
| 5 | Governance Approver (P5) | Reviews data use, consent, and policy |
| 6 | Platform Operator (P8) | Applies the approved version to the runtime — **never authors** |

## 9. Non-goal alignment

| Non-goal | How the personas keep it |
| --- | --- |
| We don't train or operate models | P6 (client MLOps) owns training, deployment, monitoring, and retraining; P4 hands off a design, not a model |
| We don't replace the CDP | P7 activates through the client's systems; the CDP remains the system of record for profile, consent, identity, and audiences |
| AI never makes the final call | P2 approves strategies, rules, and verdicts; deterministic rules decide numbers; AI only discovers, drafts, recommends, and explains |
| We don't fake trust | P5 requires authenticated approvals and disclosure of limitations; self-declared approvals are labeled as such |

## 10. Persona design decisions

| ID | Decision | Rationale |
| --- | --- | --- |
| PD-01 | Separate Marketing Strategist (P1) from Marketing Business Owner (P2) | Proposing an idea and committing the business to it are different accountabilities |
| PD-02 | Separate CI Analyst (P3) from Data Scientist (P4) | Insight and evidence review are distinct from technical design authoring |
| PD-03 | Treat Governance Approver (P5) as a cross-cutting protector supporting G3 only | Governance protects all goals but should not own a delivery outcome |
| PD-04 | Include Client MLOps Engineer (P6) as an external persona | The handoff boundary must be designed for, even though the platform does not train or operate models |
| PD-05 | Separate Marketing Operations (P7) from Platform Operator (P8) | Running campaigns and operating the platform need different skills and permissions |
| PD-06 | Platform Operator applies approved configuration and never authors business definitions | Keeps business logic traceable to its author and approver |
| PD-07 | Place verdict evaluation in the design plane; the runtime plane only emits evidence | Separates evidence production from evaluation and keeps learning next to design and reuse |

## 11. Validation questions

These questions must be validated with business stakeholders before this
document is fully locked.

| ID | Question |
| --- | --- |
| V1 | Do the eight personas cover everyone who creates, approves, executes, or operates a marketing initiative? |
| V2 | Is the split between Marketing Strategist and Marketing Business Owner reflected in how teams actually work? |
| V3 | Is the split between CI Analyst and Data Scientist reflected in how teams actually work? |
| V4 | Is the Business Owner the right persona to authorize Promote / Iterate / Retire verdicts? |
| V5 | Who approves success metrics and baselines, and when must they be agreed relative to launch? |
| V6 | Does the Governance Approver need explicit blocking rights at every gate, or only at handoff and rule changes? |
| V7 | Is the signal definition ownership chain (intent → insight → author → approve → review → apply) acceptable? |
| V8 | Does client MLOps accept the design package as the contract for training and deployment? |
| V9 | Which channels and activation responsibilities belong to Marketing Operations versus client IT? |
| V10 | Which platform responsibilities belong to the Platform Operator versus client IT? |
| V11 | What evidence must a PerformanceReport contain for a verdict to be credible? |
| V12 | Who sets and changes the deterministic verdict thresholds? |
| V13 | Until authenticated approval exists, how should self-declared approvals be labeled and limited? |

## 12. Guiding principles

- **Responsibilities, not titles.** One person may hold several personas; the
  decision rights stay separate.
- **Intent, authorship, approval, and execution are distinct.** No persona both
  authors and approves the same business definition.
- **Humans are accountable for consequential actions.** AI assists; approved
  deterministic rules decide numbers; authorized humans approve.
- **Evidence before verdicts.** Success is defined before launch and judged
  against agreed baselines.
- **Learning is part of the journey.** Every completed initiative feeds reuse.
- **Honesty about trust.** Unauthenticated approvals are disclosed, not hidden.

## 13. Completion criteria

This document is complete when:

- [x] Each persona has a purpose, example, current problems, jobs-to-be-done,
      expected outcome, responsibility boundaries, and goal contribution.
- [x] Persona distinctions are documented for the commonly confused pairs.
- [x] The end-to-end journey includes the plane-separated feedback loop.
- [x] Preliminary decision rights, including signal definition ownership, are
      documented.
- [x] Each non-goal is aligned to persona responsibilities.
- [ ] Business stakeholders have validated V1–V13.
