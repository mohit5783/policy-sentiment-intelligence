# SLOs and observability

*Status: Development in progress · Not yet deployed · Deployment plan complete · Last updated: December 2026*

PSI's one promise to its users is a checked draft on the editor's screen by 10:00 MYT on report day, with every figure traceable to its snapshot. The service level objectives below turn that promise and the steps that feed it into measurable targets, and the observability design makes each of them visible through one key: the `run_id`. All values on this page are targets set before go-live, not measured results.

## Contents

- [Service level objectives](#service-level-objectives)
- [Invariants](#invariants)
- [Error budget policy](#error-budget-policy)
- [Signals: logs, metrics, traces](#signals-logs-metrics-traces)
- [Following one run](#following-one-run)
- [Dashboards](#dashboards)
- [Alerts](#alerts)
- [Cost observability](#cost-observability)
- [Quality observability](#quality-observability)
- [Privacy in telemetry](#privacy-in-telemetry)
- [Related documents](#related-documents)
- [Sources](#sources)

## Service level objectives

Each SLO has a user it serves, a measure, a target and a window. Windows are calendar quarters unless stated.

| SLO | Serves | Measure | Target |
| --- | --- | --- | --- |
| **SLO-1 Report on time** | Editor, client | Report runs whose checked draft reaches the editor by 10:00 MYT on report day (monthly watches: the first working day of the month) | At most one late draft per watch per quarter |
| **SLO-2 Daily labelling complete** | Report day | Daily cycles whose labelling batch for the previous day's cut finishes before the next day's cut | 99% of daily cycles per watch |
| **SLO-3 Data landed** | Coverage | Source-days (one source, one day, one watch) landed in the warehouse by the report-day freeze at 07:00 MYT | 99% of source-days; every missing source-day stated in the coverage box |
| **SLO-4 Labelling quality holds** | Client, editor | Weekly drift checks whose agreement is within 0.05 of the gate score | Every check; a breach pauses that watch's report until fixed ([Evaluation plan](07-evaluation-plan.md)) |
| **SLO-5 Console available** | Editor, analysts, annotators | Successful editor-console requests, 08:00 to 18:00 MYT on working days | 99.5% per month |
| **SLO-6 Recovery started** | Editor | Failed or late runs whose re-run from the same snapshot starts within 30 minutes of escalation, 07:00 to 18:00 MYT on report days | 95% of escalations |

SLO-1 is the headline. SLO-2 and SLO-3 are leading indicators for it: when daily labelling or collection slips, report day inherits the backlog. The report-day checkpoints are the internal milestones that protect SLO-1 ([Orchestrator](agents/orchestrator.md)):

| Time (MYT) | Checkpoint |
| --- | --- |
| 07:00 | Run opens; snapshot frozen |
| 08:00 | Catch-up labelling stops; anything left is excluded and stated |
| 09:30 | Editor warned if the run is at risk |
| 10:00 | Checked draft with the editor |

## Invariants

Some properties are not objectives with a budget: any violation is an incident.

| Invariant | Checked by |
| --- | --- |
| Every figure in a report recomputes exactly from its snapshot | The critic's code checks, every round ([Critic](agents/critic.md)) |
| Every quote matches its stored mention text and `mention_id` | The critic's code checks |
| No identifying quote reaches the client | The critic, then the editor ([ADR 0009](adr/0009-aggregate-only-reporting.md)) |
| No MCP call without a `run_id`; no tool returns an identity field | The MCP servers; contract tests ([MCP tools](05-mcp-tools.md)) |
| No model call attributed to the orchestrator or hygiene | The audit log ([ADR 0007](adr/0007-deterministic-orchestrator-and-hygiene.md)) |

## Error budget policy

| Situation | Response |
| --- | --- |
| SLO-1: one late draft for a watch in the quarter | Post-incident review within a week; the cause gets a fix or a runbook change |
| SLO-1: a second late draft for any watch in the quarter | Routine deploys pause, except fixes for the cause, until the review's actions are done |
| SLO-2 or SLO-3 below target for two weeks running | Review of batch staggering, collector retries and Meltwater coverage ([Risk register](risk-register.md)) |
| SLO-4 breach | The watch's report pauses; the fix passes the release gate before reports resume |
| SLO-5 below target in a month | Review of console capacity and dependencies |
| Any invariant broken | Incident response ([Security and threat model](11-security-and-threat-model.md#incident-response)) |

## Signals: logs, metrics, traces

| Signal | Where | Convention |
| --- | --- | --- |
| Logs | Cloud Logging | Structured JSON; every line carries `run_id` (daily executions use `d-<watch_id>-<yyyymmdd>`), `watch_id`, service and version; events named `<object>.<verb>`, such as `task.dispatched` or `checkpoint.missed` |
| Metrics | Cloud Monitoring | Named `psi/<service>/<metric>`, such as `psi/orchestrator/draft_ready_minutes`; labels such as `watch_id`, `skill`, `reason`, `lang`; `run_id` is never a metric label, so cardinality stays bounded, and is reached through logs instead |
| Traces | Cloud Trace | One trace per run step; A2A calls, MCP calls and model calls are spans carrying `run_id`, `skill` or tool name, and model and prompt versions |
| Audit | `ops.audit_log` and Cloud Audit Logs | Every tool call, model call and report version, with ids and parameters only ([Data model](04-data-model.md)) |

Each agent's spec lists the metrics it emits ([Agents](agents/README.md)).

## Following one run

Because every log line, span and audit row carries the `run_id`, one query answers "what happened in this run":

1. **Run state.** The `psi.runs` rows for the `run_id` give the state history, from freeze to release.
2. **Tasks.** The orchestrator's task records give each A2A task, its attempts and its terminal state.
3. **Calls.** `ops.audit_log` gives every MCP and model call in order, with parameters and result sizes.
4. **Figures.** The findings pack ties every figure to its metric, `metric_version`, parameters and `snapshot_id`; `run_metric` recomputes it.
5. **Report.** The report store gives each draft version, the critic result per round, and the editor's approval.

The editor console shows the same timeline in plain language for the editor: run opened, data complete, labelling complete, findings ready, draft round 1, critic result, and so on.

## Dashboards

| Dashboard | For | Shows |
| --- | --- | --- |
| Report day | Platform engineer, editor | Open runs per watch, current state, time to each checkpoint, critic rounds, escalations |
| Daily cycle | Platform engineer | Collection per source and watch, the daily cut time, batch slots in use and queue depth, batch job durations, unlabelled counts |
| Data quality | Platform engineer, editor | Source-day completeness against the trailing 28-day median, share set aside per reason, `bot_score` distribution, off-topic share per watch |
| Model quality | Platform engineer, development lead | Drift-check agreement per watch and language, confidence per language, label-share shifts, invalid-output rate, canary shadow agreement |
| Cost | Development lead | Tokens and estimated spend per run and agent against planning figures, catch-up spend, billing against the infrastructure allowance |
| Security | Platform engineer | Denied tool calls, calls without `run_id`, reads of the hash salt, the Meltwater token or the raw bucket, card refusals, console sign-ins |

## Alerts

Alerts go to the person who can act. The platform engineer is on call for report days; the editor receives plain-language notices in the console.

| Alert | Fires when | Goes to | Runbook |
| --- | --- | --- | --- |
| Checkpoint at risk | The run has not reached `editor_review` by 09:30 MYT | Editor, platform engineer | [Report day](runbooks/report-day.md) |
| Checkpoint missed | 10:00 MYT passes without a checked draft | Editor, platform engineer, development lead | [Report day](runbooks/report-day.md) |
| Batch job late or failed | Sunday's labelling job not finished by 07:00 MYT Monday, or any job fails | Platform engineer | [Batch job failure](runbooks/batch-job-failure.md) |
| Source missing | A Meltwater or platform source-day has not landed by the 04:00 MYT cut, or falls below a quarter of its trailing 28-day median | Platform engineer; the editor at the report-day freeze if a Meltwater day is still missing | [Meltwater outage](runbooks/meltwater-outage.md) |
| Drift check breach | Agreement more than 0.05 below the gate score | Platform engineer, editor | [Model rollback](runbooks/model-rollback.md) |
| Invalid output spike | First-attempt invalid rate above twice its trailing 28-day median | Platform engineer | [Model rollback](runbooks/model-rollback.md) |
| Upstream defect | Any critic check finds a figure or quote that does not match the findings pack | Platform engineer, at once | [Report day](runbooks/report-day.md) |
| Identity or access anomaly | A read of the salt or raw bucket by an unexpected principal; repeated denied tool calls; a call without `run_id` | Platform engineer, development lead | [Security and threat model](11-security-and-threat-model.md#incident-response) |
| Cost above plan | Weekly tokens for an agent above twice its planning figure, or billing reaching the infrastructure allowance | Development lead | [Token economics](09-token-economics.md) |

## Cost observability

Token counts come from each model response, so cost is measured, not estimated after the fact.

| Measure | Compared with |
| --- | --- |
| Labelling tokens and spend per watch per week | US$2.37 a week at the planning volume ([Token economics](09-token-economics.md)) |
| Catch-up spend per weekly run | At most US$0.34 |
| Report crew spend per weekly run | US$3.89: analyst US$2.42, writer US$1.12, critic US$0.33, cluster naming about US$0.01 |
| Infrastructure spend per month | The US$1,000 allowance, with a billing budget alert |

After Phase 1 the planning volume and token assumptions are replaced by measured values, and these comparison lines are recomputed.

## Quality observability

| Signal | Why it matters |
| --- | --- |
| Weekly drift-check agreement per watch | The SLO-4 measure; catches silent label drift ([R-18](risk-register.md)) |
| Confidence distribution per language | A fall in one language warns of a problem before the drift check does ([R-15](risk-register.md)) |
| Label shares per language against the trailing 28 days | A sudden shift may be real opinion or a model problem; it prompts a look, not an automatic action |
| Canary shadow agreement | Reviewed before promoting a new classifier version |
| Critic first-round pass rate and blocking fixes by check | Writer quality, and the editor's workload ([R-29](risk-register.md)) |
| Editor send-backs and edit classes | The Gate 2 evidence, and the clearest sign of report quality ([Roadmap](roadmap.md)) |
| Share set aside as likely bots | Coordinated activity around a policy ([R-04](risk-register.md)) |

## Privacy in telemetry

- Logs, metrics and traces carry ids, counts and versions, never comment text, quotes, `author_hash` or `author_signals` values.
- Prompts and completions are not written to production logs. Debugging a label works from `mention_id` and the stored text, under a time-bound, logged grant.
- Free-text tool parameters are logged as a SHA-256 and a length, not as text ([Data model](04-data-model.md)).
- Report text stays in the report store; telemetry refers to report versions by id.

## Related documents

- [Orchestrator](agents/orchestrator.md) and the other [agent specs](agents/README.md)
- [System design](02-system-design.md)
- [Evaluation plan](07-evaluation-plan.md)
- [Token economics](09-token-economics.md)
- [Deployment strategy](10-deployment-strategy.md)
- [Security and threat model](11-security-and-threat-model.md)
- [Risk register](risk-register.md)
- Runbooks: [report day](runbooks/report-day.md), [batch job failure](runbooks/batch-job-failure.md), [Meltwater outage](runbooks/meltwater-outage.md), [model rollback](runbooks/model-rollback.md)

## Sources

This document cites no external sources; its targets and signals come from the design documents linked above.
