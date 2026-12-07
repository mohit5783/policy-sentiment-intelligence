# Runbook: report day

*Status: Development in progress · Not yet deployed · Deployment plan complete · Last updated: December 2026*

Use this runbook on every report day: Monday for weekly watches, and the first working day of the month for monthly watches. The run opens at 07:00 MYT and the checked draft must reach the editor by 10:00 MYT ([SLO-1](../12-slos-and-observability.md#service-level-objectives)). Most report days need no action; this page says what to watch at each checkpoint and what to do when something slips.

## Roles

| Role | On report day |
| --- | --- |
| Platform engineer (on call) | Watches the report-day dashboard from 07:00 MYT; acts on alerts; starts re-runs |
| Editor | Receives the draft, approves, edits or sends back, and releases the report; told at once of any data gap |
| Backup editor | A second person with the editor role in SSO, ready if the editor is unavailable |
| Development lead | Told if 10:00 MYT is missed; decides what to tell the client |

## The day at a glance

| Time (MYT) | What happens | Who acts |
| --- | --- | --- |
| 00:30 | Collectors pull the previous day's data for every active watch | Automatic |
| By 04:00 | The daily cut closes, when every source has landed or at 04:00 at the latest; hygiene, embedding and the labelling batch follow | Automatic |
| 07:00 | `report-day` starts; the orchestrator's `due_watches` step finds the watches due today; each run opens and its snapshot is frozen | Automatic; platform engineer watches |
| 07:00 to 08:00 | Completeness check; final-day catch-up labelling | Automatic |
| 08:00 | Catch-up stops; anything still unlabelled is excluded and stated in the coverage box; the period-wide hygiene pass runs and the snapshot is sealed | Automatic |
| 08:00 to 10:00 | Analyst builds the findings pack; writer drafts; critic checks; at most two rounds of fixes | Automatic |
| 09:30 | If the run is not with the editor, the editor and platform engineer are warned | Platform engineer acts |
| 10:00 | Checked draft with the editor | Editor |
| After 10:00 | Editor approves, edits or sends back; releases the approved report as a PDF to named recipients | Editor |

## Before 07:00: quick checks

The platform engineer checks the daily-cycle dashboard ([Dashboards](../12-slos-and-observability.md#dashboards)):

1. Every source for every due watch landed for each day of the period. For a Meltwater day missing at the cut, follow [Meltwater outage](meltwater-outage.md); if it is still missing at the freeze, the editor is told at once.
2. The previous day's labelling batch is running or finished. If it failed or is stuck, follow [Batch job failure](batch-job-failure.md); report day still proceeds, because catch-up labels the remainder until 08:00.
3. No due watch is on drift hold. A watch on hold opens no run today; the editor has already been told ([Model rollback](model-rollback.md)).

## 07:00 to the seal: freeze, catch-up, seal

**Normal:** each due watch shows a run moving from `opened` through freeze and catch-up, then, after 08:00 MYT, the period-wide hygiene pass and the seal, on the report-day dashboard.

| If you see | Do this |
| --- | --- |
| A freeze fails after its retries | The run fails and escalates to you and the editor. Check the orchestrator's logs for the `run_id` (command below). Fix the cause, then start a re-run from the editor console; it reuses the same `run_id` and `snapshot_id`. |
| A completeness warning (a source-day below a quarter of its trailing 28-day median) | Confirm whether the gap is real. A confirmed gap goes into the coverage box; an unconfirmed warning does not. Never fill a gap by hand. |
| Catch-up still running near 08:00 | Nothing to do. At 08:00 it stops; remaining mentions are excluded and stated. |

Reading a run's logs:

```text
gcloud logging read 'jsonPayload.run_id="<run_id>"' --project=<prod project> --freshness=1d
```

## 08:00 to 10:00: findings, draft, checks

**Normal:** the run moves through `analysing`, `drafting` and `checking`, and reaches `editor_review` with a critic pass, usually within one or two rounds.

| If you see | Do this |
| --- | --- |
| A task fails after the orchestrator's retry | The run moves to `failed` and you are told. Read the task's reason in `run_status`. Fix the cause and start a re-run from the editor console. A re-run continues from the sealed snapshot and gives the same figures. |
| Reason `model_unavailable` | The orchestrator never swaps models. Follow [Model rollback](model-rollback.md) to switch the job to a fallback that holds a current gate pass, then re-run. |
| A critic check finds a figure or quote that does not match the findings pack | This is an upstream defect, not a writing problem, and it alerts at once. Do not release anything from this run until the analyst or metric fault is found. |
| 09:30 warning | Tell the editor where the run is and your estimate. Keep working the cause. |
| Third critic failure | No action from you. The draft reaches the editor marked as failed, with the critic's notes; identifying quotes are already removed. |

## 10:00 and after: the editor

1. Open the draft in the editor console. Read the critic's notes and the coverage and limits box first.
2. Choose one of the eight headline variants, or edit one. Every headline must state the dominant sentiment and contain no em dash.
3. Approve, edit or send back:
   - **Approve** when the draft is ready. Minor wording edits are fine; an edit that changes a figure or quote is checked again against the snapshot.
   - **Send back** for a new writer and critic cycle on the same snapshot, with the same two-round limit.
4. Release the approved report. The console shares it as a PDF with the named client recipients through a sign-in link that expires after 30 days. Never send it as an email attachment.
5. Mark any correction you want applied from now on as standing; it joins the watch memory.

## If 10:00 MYT is missed

1. The editor tells the client's policy team the report is late and gives a new time, without technical detail.
2. The platform engineer keeps working the run. A re-run started after 10:00 has no 10:00 deadline, and if it starts after 08:00, its catch-up labels nothing; any unlabelled mentions are stated in the coverage box.
3. The development lead is told. One late draft per watch per quarter is within [SLO-1](../12-slos-and-observability.md#service-level-objectives); a second pauses routine deploys under the error budget policy.
4. Write a short post-incident review within a week.

## Monthly watches

The same steps apply on the first working day of the month, over the previous calendar month, with month-on-month trend lines. The working-day calendar is an admin setting; check it before a public holiday at the start of a month.

## After the report

- The weekly drift sample for each watch is drawn on Monday from the previous week's labels; annotators label it during the week ([Evaluation plan](../07-evaluation-plan.md)).
- Token spend for the run appears on the cost dashboard; a run far above the planning figures is worth a look ([Token economics](../09-token-economics.md)).

## Related documents

- [Orchestrator](../agents/orchestrator.md)
- [System design](../02-system-design.md)
- [SLOs and observability](../12-slos-and-observability.md)
- [Batch job failure](batch-job-failure.md)
- [Meltwater outage](meltwater-outage.md)
- [Model rollback](model-rollback.md)
- [PRD](../01-prd.md)
