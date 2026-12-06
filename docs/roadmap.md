# Solution definition roadmap

This tracker lists the nine deliverables that together define the Aurora
platform, from business definition to physical architecture. Each deliverable
builds on the ones before it. Locked deliverables change only through a recorded
stakeholder decision.

| # | Deliverable | Status | Document |
| --- | --- | --- | --- |
| 1 | Vision, Goals, KPIs, and Non-goals | **Locked** | [charter.md](charter.md) |
| 2 | Personas & Jobs-to-be-Done | **Locked** | [personas.md](personas.md) |
| 3 | End-to-End Business Journeys | **Locked** | [journeys.md](journeys.md) |
| 4 | Business Capability Map | **Draft — pending review** | [capability-map.md](capability-map.md) |
| 5 | Platform Responsibility Boundaries and Decision Rights | **Next** | — |
| 6 | MVP Scope & Success Targets | Not started | — |
| 7 | Architecture Tenets | Not started | — |
| 8 | Logical Architecture | Not started | — |
| 9 | Physical Architecture | Not started | — |

## 1. Vision, Goals, KPIs, and Non-goals — Locked

The vision, goals G1–G4, KPIs, non-goals, use-case index, and drift test.

## 2. Personas & Jobs-to-be-Done — Locked

Personas P1–P8, jobs-to-be-done, responsibility boundaries, the 12-step journey,
and preliminary decision rights.

## 3. End-to-End Business Journeys — Locked

Three journeys, each with a successful path and unhappy paths. See
[journeys.md](journeys.md).

| ID | Journey | Business question | Primary goals |
| --- | --- | --- | --- |
| BJ-01 | New Marketing Initiative | Can we turn a new marketing idea into a proven business outcome? | G1, G2, G3, G4 |
| BJ-02 | Reuse-First Marketing Initiative | Can we deliver faster by reusing what already exists? | G1, G4 |
| BJ-03 | Underperforming Initiative | Can we learn from poor or inconclusive results and take appropriate action? | G3, G4 |

## 4. Business Capability Map — Draft, pending review

Fifteen business capabilities: eleven grouped under goals G1–G4 and four
cross-cutting. See [capability-map.md](capability-map.md).

| Group | Capabilities |
| --- | --- |
| G1 — Build faster | BC01 Initiative Management, BC02 Asset Discovery and Reuse, BC03 Solution Design, BC04 Implementation Handoff |
| G2 — Decide faster | BC05 Customer Signal Management, BC06 Marketing Decisioning |
| G3 — Prove it worked | BC07 Experiment and Measurement Design, BC08 Performance Feedback, BC09 Evidence Evaluation |
| G4 — Learn from results | BC10 Continuous Learning, BC11 Asset Lifecycle Management |
| Cross-cutting | BC12 Governance and Decision Rights, BC13 Platform Administration and Operations, BC14 Integration and Information Exchange, BC15 Trust and Traceability |

## 5. Platform Responsibility Boundaries and Decision Rights

Final responsibility boundaries between the definition layer, design plane,
runtime plane, client MLOps, the CDP, and client IT, and confirmed decision
rights (building on the preliminary matrix in personas.md).

## 6. MVP Scope & Success Targets

The minimum scope that proves the vision, with KPI baselines and measurable
targets agreed with business stakeholders.

## 7. Architecture Tenets

The principles that constrain architecture decisions across both planes.

## 8. Logical Architecture

Logical components, responsibilities, and contracts across the design and
runtime planes.

## 9. Physical Architecture

Deployment, infrastructure, security, and operational architecture.
