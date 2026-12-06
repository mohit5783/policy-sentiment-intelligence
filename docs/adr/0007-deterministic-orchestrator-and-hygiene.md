# ADR 0007: Deterministic orchestrator and hygiene

*Status: Development in progress · Not yet deployed · Deployment plan complete · Last updated: December 2026*

**Decision status:** Accepted, December 2026

No LLM controls a run and no LLM scores bots. The orchestrator is deterministic Python code on Cloud Run whose durable step sequence lives in Cloud Workflows, and hygiene scores every mention with rules and statistics. Of the seven agent services, these two use no model, so the parts that decide what happens and what counts carry no model judgement.

## Context

Two jobs in PSI decide what the rest of the system sees.

- **Run control.** A weekly run opens at 07:00 MYT on Monday, freezes a snapshot, checks completeness, labels any final-day mentions still in a batch, makes a week-wide hygiene pass, then calls the analyst, writer and critic in turn. The draft must reach the editor by 10:00 MYT (NFR-2). The step order never changes between runs; what changes is timing, failures and retries.
- **Noise removal.** Hygiene sets aside duplicates, likely bots and off-topic matches before any model sees them (FR-8), and its `bot_score` feeds net sentiment as the weight (1 − `bot_score`). A change in hygiene therefore changes every headline figure.

Both jobs sit on the audit path. Every figure must trace to a `snapshot_id` and recompute to a 100% match (NFR-3), and a failed run must re-run from its snapshot with the same figures (NFR-8). Comments are untrusted text, and a coordinated campaign is, by definition, an adversary writing that text (R-04, R-20).

## Decision

**Orchestrator.** The orchestrator is a deterministic Python service on Cloud Run. It is an A2A client to the other six agents and publishes its own signed agent card with two skills, `start_run` and `run_status`. Cloud Scheduler starts each run. The run's durable step sequence (retries, waits for batch jobs, timeouts) is a Cloud Workflows workflow that calls the orchestrator service step by step. So every agent is a Cloud Run service, and "workflow code on Cloud Workflows" means the step sequence.

```mermaid
sequenceDiagram
    participant S as Cloud Scheduler
    participant W as Cloud Workflows
    participant O as Orchestrator
    participant A as Specialist agents
    participant E as Editor
    S->>W: start weekly run, Monday 07:00 MYT
    W->>O: open run, freeze snapshot
    W->>O: completeness check and catch-up
    O->>A: A2A tasks, contextId = run_id
    A-->>O: artifacts with references only
    W->>O: poll task state, retry or time out
    O-->>E: checked draft by 10:00 MYT, or escalation
```

Notice that Cloud Workflows holds the waiting and retrying, while every decision about the run's content is a call into code that the orchestrator owns.

Rules the orchestrator follows:

1. One run per watch per report day; a re-run reuses the same `run_id` and `snapshot_id` (FR-11).
2. The writer and critic loop at most twice; a third failure goes to the editor with the critic's notes.
3. When the 10:00 MYT deadline is at risk, it escalates to the editor; it never skips a check.
4. It accepts only agents whose signed cards are in its registry, and sends references, never comment text.
5. It staggers daily batch submissions across watches (see [ADR 0008](0008-batch-labelling-50-per-request.md)).

**Hygiene.** Hygiene is a Cloud Run service with no LLM. It scores each new mention daily and makes a week-wide pass on report day, because bursts show only across days. Its signals are account age, posting rate, near-identical text across accounts within minutes, and odd-hour bursts, read from `author_signals` and grouped by `author_hash`. It writes `bot_score` (0 to 1) and campaign flags through `write_hygiene(batch)`. It never claims who ran a campaign.

Hygiene rules and their thresholds are versioned in git like prompts. The hygiene version is stored on every row hygiene writes and pinned in the snapshot, so a run re-reads exactly the scores it used.

## Alternatives considered

| Alternative | What it offers | Why rejected |
| --- | --- | --- |
| LLM planner agent that decides the next step | Flexible handling of odd cases without new code | Two runs on the same snapshot could take different paths, which breaks re-run with the same figures (NFR-8). A planner's reasoning is harder to audit than a step list. A planner that reads any model output is exposed to prompt injection from comments (R-20). The steps are known in advance, so flexibility buys little. |
| LLM-based bot detection | Can read tone and style that simple signals miss, such as aged accounts posting varied text | It needs a model call on every mention, including the 20% the pre-filter exists to remove before any model. Its reasons are opaque, so the share removed as bots cannot be explained to the editor. The text it judges is written by the adversary it is judging. Its scores would drift with model versions and move net sentiment for reasons unrelated to the public. |
| General workflow engine such as Temporal | Durable execution, long waits, retries, versioned workflows in Python | Capable and a fair fit. Rejected for operational weight: a self-hosted cluster or a separately procured hosted service to run, patch and secure. Cloud Workflows already covers retries, waits and timeouts inside the same project and VPC Service Controls perimeter, and PSI's sequences are short and linear. |
| Cloud Composer (managed Airflow) | Mature scheduling of batch DAGs, many operators | Heavier: a standing environment for a handful of short runs a week, which works against Cloud Run scaling to zero. Airflow suits data pipelines more than per-run task hand-offs with push notifications and an editor escalation. |
| Orchestration inside one agent process (no workflow service) | Simplest code | A container restart mid-run loses state, and waits of hours for batch jobs would hold a service open. Phase 1 runs agents in one process, but the step sequence already uses the final interfaces. |

## Consequences

Positive:

- The same snapshot gives the same run path and the same hygiene scores, which the 100% recomputation check needs.
- A new run behaviour is a code change with tests, reviewed like any other change, not a prompt edit.
- No model call in control flow or bot scoring means no token cost there and no injection path through those agents.
- Hygiene's reasons are inspectable: each flag names the signal that fired.
- Lower key-person risk (R-28): there is no hidden model judgement in the parts that run the system.

Negative:

- Unusual situations (a source arriving late, a partial batch) need a coded path; until one exists, the orchestrator escalates to the editor, who sees more escalations early on.
- Rules miss what they were not written for. Aged accounts posting varied text can pass every signal, which is why every report shows the unweighted figure beside the weighted one (R-04).
- Hygiene thresholds need tuning per platform and per watch, and every change moves net sentiment. Each change gets a new hygiene version, and comparisons across versions must say so.
- Two Google Cloud services (Workflows and Scheduler) are added to the deployment and to Terraform.

## How we will know it is working

| Check | Expected | Linked to |
| --- | --- | --- |
| Re-run of a past run from its snapshot | Same steps, same figures, 100% match | NFR-3, NFR-8, [Evaluation plan](../07-evaluation-plan.md) |
| Checked draft with the editor by 10:00 MYT | Every weekly run, or a logged escalation | NFR-2, R-23 |
| Escalations per run | Falling as coded paths replace escalations | R-29 |
| Share removed as bots, week on week | No unexplained jump; any jump reviewed | R-04 |
| Weighted versus unweighted net sentiment | Divergence explained by hygiene flags | R-04, R-12 |
| Hygiene version change | Replayed over recent snapshots before it ships; effect on the share set aside and net sentiment recorded | R-04, R-18 |
| Model calls attributed to the orchestrator or hygiene in the audit log | None | NFR-9 |

## Related documents

- [Orchestrator agent](../agents/orchestrator.md), [Hygiene agent](../agents/hygiene.md), [Agents overview](../agents/README.md)
- [System design](../02-system-design.md), [Architecture](../03-architecture.md), [Data model](../04-data-model.md)
- [Evaluation plan](../07-evaluation-plan.md), [SLOs and observability](../12-slos-and-observability.md)
- [Report-day runbook](../runbooks/report-day.md), [Risk register](../risk-register.md)
- [ADR 0006](0006-a2a-between-agents-mcp-for-tools.md), [ADR 0008](0008-batch-labelling-50-per-request.md)

## Sources

- Deploy A2A agents to Cloud Run: https://docs.cloud.google.com/run/docs/deploy-a2a-agents
- A2A v1.0 builder's guide (AAIF): https://aaif.io/blog/a2a-v1-0-a-builder-s-guide-part-1-discovery-tasks-and-clients
