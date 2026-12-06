# Solution definition roadmap

This tracker lists the nine deliverables that together define the Aurora
platform, from business definition to physical architecture. Each deliverable
builds on the ones before it. Locked deliverables change only through a recorded
stakeholder decision.

| # | Deliverable | Status | Document |
| --- | --- | --- | --- |
| 1 | Vision, Goals, KPIs, and Non-goals | **Locked** | [charter.md](charter.md) |
| 2 | Personas & Jobs-to-be-Done | **Locked — pending stakeholder validation** of V1–V13 | [personas.md](personas.md) |
| 3 | End-to-End Business Journeys | **Draft — pending validation** | [journeys.md](journeys.md) |
| 4 | Business Capability Map | **Next** | — |
| 5 | Platform Responsibility Boundaries and Decision Rights | Not started | — |
| 6 | MVP Scope & Success Targets | Not started | — |
| 7 | Architecture Tenets | Not started | — |
| 8 | Logical Architecture | Not started | — |
| 9 | Physical Architecture | Not started | — |

## 1. Vision, Goals, KPIs, and Non-goals — Locked

The vision, goals G1–G4, KPIs, non-goals, use-case index, and drift test.

## 2. Personas & Jobs-to-be-Done — Locked, pending stakeholder validation

Personas P1–P8, jobs-to-be-done, responsibility boundaries, the 12-step journey,
and preliminary decision rights. Stakeholders must still validate questions
V1–V13.

## 3. End-to-End Business Journeys — Draft, pending validation

Three journeys, each with a successful path and unhappy paths. See
[journeys.md](journeys.md).

| ID | Journey | Business question | Primary goals |
| --- | --- | --- | --- |
| BJ-01 | New Marketing Initiative | Can we turn a new marketing idea into a proven business outcome? | G1, G2, G3, G4 |
| BJ-02 | Reuse-First Marketing Initiative | Can we deliver faster by reusing what already exists? | G1, G4 |
| BJ-03 | Underperforming Initiative | Can we learn from poor or inconclusive results and take appropriate action? | G3, G4 |

## 4. Business Capability Map

The business capabilities needed to deliver the journeys, mapped to goals and
use cases.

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
