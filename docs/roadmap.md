# Solution definition roadmap

This tracker lists the nine deliverables that together define the Aurora
platform, from business definition to physical architecture. Each deliverable
builds on the ones before it. Locked deliverables change only through a recorded
stakeholder decision.

| # | Deliverable | Status | Document |
| --- | --- | --- | --- |
| 1 | Vision, Goals, KPIs, and Non-goals | **Locked** | [charter.md](charter.md) |
| 2 | Personas & Jobs-to-be-Done | **Locked — pending stakeholder validation** of V1–V13 | [personas.md](personas.md) |
| 3 | End-to-End Business Journeys | **Next** | — |
| 4 | Business Capability Map | Not started | — |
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

## 3. End-to-End Business Journeys — Next

Three journeys, each with a happy path and unhappy paths:

| Journey | Scenario | Example unhappy paths |
| --- | --- | --- |
| J1 — New initiative | A marketing idea with no suitable existing asset goes from intake to an authorized verdict | Data is not feasible; governance blocks the design; insufficient experiment sample |
| J2 — Reuse-first | A new idea is largely satisfied by an existing model, segment, rule, or past experiment | Reuse candidate fails fit on population or horizon; reused asset was previously retired |
| J3 — Underperforming: iterate or retire | A deployed initiative misses its agreed success metrics | Evidence is inconclusive; Business Owner overrides or defers the verdict |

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
