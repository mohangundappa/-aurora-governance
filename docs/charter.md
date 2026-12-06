# Aurora platform charter

**Status:** Locked

This charter defines why the Aurora platform exists and how every capability in
Aurora Model Studio (design plane) and Aurora Intelligence (runtime plane) is
judged. Changes require an explicit, recorded business stakeholder decision.

## Vision

> Help marketing teams go from "we have an idea" to "we know it worked" — faster, and with proof.

## Goals

### G1 — Build faster

Don't start from scratch. Discover existing models, customer segments, business
rules and past experiments. Reuse what is relevant and quickly turn marketing
ideas into ready-to-build designs.

### G2 — Decide faster

Turn customer behavior into timely marketing decisions — not days later in a
batch report. Help marketing teams determine what action to take, when to take
it and under what conditions.

### G3 — Prove it worked

Define what success looks like before launching a campaign or model. Measure
actual results against agreed success metrics and baselines. Use experiments
wherever possible to understand what made the difference.

### G4 — Learn from results

Capture real performance so the next idea starts smarter. Reuse what worked,
improve what underperformed and retire what no longer delivers value.

## KPIs

| Goal | Primary KPI | Supporting KPI |
| --- | --- | --- |
| G1 — Build faster | Time from marketing idea to approved ready-to-build design | Percentage of designs reusing existing assets |
| G2 — Decide faster | Time from customer behavior to actionable marketing decision | Percentage of decisions made within expected time |
| G3 — Prove it worked | Percentage of completed initiatives supported by credible evidence of business outcomes | Incremental business value demonstrated through experiments (revenue, conversion, retention) |
| G4 — Learn from results | Percentage of new initiatives leveraging past learnings | Percentage of completed initiatives whose results are captured and made available for future use |

> **Note:** Establish baselines for each KPI and agree measurable targets with
> business stakeholders. Review periodically.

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
