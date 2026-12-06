# Aurora Governance

This repository is the single source of truth for the **platform-level business
definition** of Aurora: the vision, goals, KPIs, non-goals, personas, use cases,
and business journeys that both Aurora applications implement.

It contains no application code. Product repositories implement this definition;
they do not restate it. When an application repository needs the vision, a goal,
a KPI, or a persona, it links here instead of copying the content.

> Aurora Hotels is a **fictional** business used to make the platform concrete.
> Names, scenarios, and figures in these documents are illustrative, not measured
> commercial results.

## Three layers

| Layer | Repository | Responsibility |
| --- | --- | --- |
| Definition layer | `aurora-governance` (this repo) | Locked business definition: vision, goals, KPIs, non-goals, personas, use cases, journeys |
| Design plane | [`aurora-model-studio`](https://github.com/mohangundappa/aurora-model-studio) | Turns a marketing idea into an evidence-backed, human-approved, ready-to-build design; evaluates runtime performance evidence and determines the verdict |
| Runtime plane | [`aurora-intelligence`](https://github.com/mohangundappa/aurora-intelligence) | Turns customer behavior into timely, explainable, consent-enforced decisions; runs experiments and emits performance evidence |

```text
aurora-governance   (what and why: the definition both planes implement)
        │
        ├── aurora-model-studio   (design plane:  idea → approved design; evidence → verdict)
        │
        └── aurora-intelligence   (runtime plane: behavior → decision → measured outcome)
```

## Contents

| Document | Purpose | Status |
| --- | --- | --- |
| [Charter](docs/charter.md) | Vision, goals G1–G4, KPIs, non-goals, use-case index, drift test | Locked |
| [Personas & Jobs-to-be-Done](docs/personas.md) | Personas P1–P8, jobs, boundaries, journey, decision rights | Locked |
| [End-to-End Business Journeys](docs/journeys.md) | BJ-01 new initiative, BJ-02 reuse-first, BJ-03 underperforming initiative | Locked |
| [Business Capability Map](docs/capability-map.md) | Capabilities BC01–BC15 by goal, with plane, persona, journey and KPI mappings | Draft — pending review |
| [Use cases](docs/use-cases.md) | Consolidated UC-01–UC-16 index across both planes | Current |
| [Roadmap](docs/roadmap.md) | The nine-deliverable solution definition tracker | Current |

## How to use this repository

- **Every new capability** in either application must cite a goal (G1–G4) and a
  use case (UC-01–UC-16). Apply the drift test from the charter:
  *"Does this help a marketing idea become a proven result faster?"*
- **Locked documents** change only through a pull request that records the
  reason for the change and the business stakeholder who agreed to it.
- **Application repositories** link to this repository for platform definition
  and keep only implementation-specific documentation (APIs, architecture,
  runbooks, detailed design-plane or runtime-plane use cases).
