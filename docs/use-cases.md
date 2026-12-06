# Aurora platform use cases (UC-01–UC-16)

This is the consolidated use-case index for the Aurora platform. Every capability
in either application must cite one of these use cases and a goal from the
[charter](charter.md) (G1–G4). Personas (P1–P8) are defined in
[personas.md](personas.md).

| Range | Plane | Repository | Detailed definitions |
| --- | --- | --- | --- |
| UC-01–UC-09 | Design plane | aurora-model-studio | [Model Studio use-case guide](https://github.com/mohangundappa/aurora-model-studio/blob/main/docs/use-cases.md) |
| UC-10–UC-15 | Runtime plane | aurora-intelligence | Summarized below; see the [capability guide](https://github.com/mohangundappa/aurora-intelligence/blob/main/docs/capability-guide.md) |
| UC-16 | Both planes | Both | Defined in full below |

## Design plane — Aurora Model Studio (UC-01–UC-09)

The detailed definitions (trigger, inputs, flow, output, success evidence,
boundary, entry points) live in aurora-model-studio's
[`docs/use-cases.md`](https://github.com/mohangundappa/aurora-model-studio/blob/main/docs/use-cases.md). They are not duplicated here.

| ID | Short name | Use case | Primary personas | Goals |
| --- | --- | --- | --- | --- |
| UC-01 | Catalog | [Build an evidence-backed catalog of existing assets](https://github.com/mohangundappa/aurora-model-studio/blob/main/docs/use-cases.md#uc-01--build-an-evidence-backed-catalog-of-existing-assets) | P3, P4, P5 | G1, G4 |
| UC-02 | Reuse | [Decide whether to reuse, adapt, or investigate further](https://github.com/mohangundappa/aurora-model-studio/blob/main/docs/use-cases.md#uc-02--decide-whether-to-reuse-adapt-or-investigate-further) | P3, P4, P1 | G1, G4 |
| UC-03 | Feasibility | [Identify data and instrumentation gaps before development](https://github.com/mohangundappa/aurora-model-studio/blob/main/docs/use-cases.md#uc-03--identify-data-and-instrumentation-gaps-before-development) | P4, P3 | G1 |
| UC-04 | Targeting | [Draft and inspect targeting and label SQL](https://github.com/mohangundappa/aurora-model-studio/blob/main/docs/use-cases.md#uc-04--draft-and-inspect-targeting-and-label-sql) | P4 | G1 |
| UC-05 | Features | [Propose features without silently making them trusted](https://github.com/mohangundappa/aurora-model-studio/blob/main/docs/use-cases.md#uc-05--propose-features-without-silently-making-them-trusted) | P4, P5 | G1 |
| UC-06 | Experiment design | [Define a bounded experiment](https://github.com/mohangundappa/aurora-model-studio/blob/main/docs/use-cases.md#uc-06--define-a-bounded-experiment) | P4, P3, P2 | G3 |
| UC-07 | Handoff | [Hand an approved design to the runtime team](https://github.com/mohangundappa/aurora-model-studio/blob/main/docs/use-cases.md#uc-07--hand-an-approved-design-to-the-runtime-team) | P4, P2, P5, P6 | G1 |
| UC-08 | Explainability | [Explain decisions and inspect change impact](https://github.com/mohangundappa/aurora-model-studio/blob/main/docs/use-cases.md#uc-08--explain-decisions-and-inspect-change-impact) | P5, P2, P3 | G3 |
| UC-09 | Re-import | [Refresh source knowledge while preserving lineage](https://github.com/mohangundappa/aurora-model-studio/blob/main/docs/use-cases.md#uc-09--refresh-source-knowledge-while-preserving-lineage) | P3, P4 | G1, G4 |

## Runtime plane — Aurora Intelligence (UC-10–UC-15)

| ID | Short name | Use case | Primary personas | Goals | Reference |
| --- | --- | --- | --- | --- | --- |
| UC-10 | Ingest | Ingest and quarantine events | P8, P7 | G2 | [Event catalog](https://github.com/mohangundappa/aurora-intelligence/blob/main/docs/event-catalog.md) |
| UC-11 | Signals | Compute and explain signals | P4, P8, P3 | G2 | [Signal catalog](https://github.com/mohangundappa/aurora-intelligence/blob/main/docs/signal-catalog.md) |
| UC-12 | Decisions | Hydrate context and apply decision policy | P2, P7 | G2 | [Capability guide §4–5](https://github.com/mohangundappa/aurora-intelligence/blob/main/docs/capability-guide.md) |
| UC-13 | Activation | Consent-enforced activation | P7 | G2 | [Capability guide §9](https://github.com/mohangundappa/aurora-intelligence/blob/main/docs/capability-guide.md) |
| UC-14 | Experiments | Run guarded experiments | P7, P3, P2 | G3 | [Capability guide §7](https://github.com/mohangundappa/aurora-intelligence/blob/main/docs/capability-guide.md) |
| UC-15 | Agent workforce | Operate a governed agent workforce | P3, P7, P5 | G2, G3 | [Capability guide §8](https://github.com/mohangundappa/aurora-intelligence/blob/main/docs/capability-guide.md) |

### UC-10 — Ingest and quarantine events

Validate incoming customer behavior events against a governed event contract,
persist valid events durably for distribution and replay, and quarantine invalid
or non-conforming events with a reason instead of silently dropping or accepting
them. **Outcome:** trustworthy behavioral input for signals and decisions.

### UC-11 — Compute and explain signals

Compute signals near-real-time from configuration-defined (YAML) signal
definitions that a Data Scientist authored and the Business Owner approved, and
record how each value was derived. A signal with no relevant evidence is refused
explicitly rather than guessed. **Outcome:** timely, explainable inputs to
decisions.

### UC-12 — Context hydration and decision policy

Hydrate customer context (current session plus history, read from the CDP
through an adapter, never owned by Aurora), then evaluate approved,
priority-ordered decision policy with eligibility, suppression, and reason
codes. Every decision is persisted with its explanation. **Outcome:** the right
action, at the right time, under approved conditions.

### UC-13 — Consent-enforced activation

Deliver decisions to MarTech channels through a provider-neutral adapter, with
consent and purpose enforced before delivery and a safe default when consent is
missing. Every activation attempt and outcome is logged durably. **Outcome:**
permitted, traceable customer actions.

### UC-14 — Guarded experiments

Assign customers to experiment variants deterministically, persist exposures and
outcomes joined by correlation ID, and measure results against the agreed
decision rule. Guards (such as a minimum sample size) prevent premature
conclusions. **Outcome:** credible evidence of incremental value.

### UC-15 — Governed agent workforce

Run deterministic workforce agents that progress an objective through analysis
steps under explicit guards. Agents may summarize and recommend, and are allowed
to refuse when evidence is missing or insufficient; they never make the final
call. **Outcome:** faster analysis without giving up human accountability.

## Feedback loop — both planes (UC-16)

### UC-16 — PerformanceReport feedback loop

**Status:** Defined; not yet implemented in either application.

**Goals:** G3 (prove it worked), G4 (learn from results).

**Personas:** P2 (authorizes the verdict), P3 (reviews evidence and reuses
learnings), P1 (reuses learnings), P6 and P7 (informed of runtime performance).

**Trigger:** a design that was handed off (UC-07) has been deployed as a
candidate in the runtime plane and has accumulated performance evidence.

**Flow:**

1. **Intelligence emits a signed PerformanceReport per deployed candidate.** The
   runtime plane packages the candidate's measured performance — experiment
   exposures and outcomes, results against the agreed success metrics and
   baseline (UC-14), and the identity and version of the design it implements —
   and signs the report so its origin and integrity can be verified.
2. **Model Studio receives it in an in-flight evaluation stage.** The design
   plane attaches the report to the originating initiative and design version.
3. **An agent summarizes the evidence; deterministic thresholds decide.** The
   agent explains what the evidence shows. Approved deterministic thresholds,
   not the agent, determine the verdict: **Promote**, **Iterate**, or
   **Retire**.
4. **An authorized human approves.** The Marketing Business Owner (P2) reviews
   the evidence and authorizes the verdict before any consequential action.
5. **The verdict feeds reuse scoring.** Promoted assets rank higher in discovery
   and reuse (UC-02); retired assets are withdrawn from active use while their
   learnings remain discoverable; iterated initiatives restart with the
   evidence attached.

**Output:** an authorized verdict linked to the PerformanceReport, the design
version, and the initiative, and an updated reuse signal for future discovery.

**Boundary:**

> Intelligence emits performance evidence. Model Studio evaluates that evidence
> and determines the verdict. Authorized humans retain accountability for
> consequential actions.

The runtime plane never decides the verdict, and AI never decides a threshold
or a verdict.

**Success evidence:** every completed initiative has a stored PerformanceReport
and an authorized verdict, and new initiatives can discover and reuse those
results (charter G3 and G4 KPIs).
