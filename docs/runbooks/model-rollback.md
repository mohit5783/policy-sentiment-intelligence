# Runbook: model rollback

*Status: Development in progress · Not yet deployed · Deployment plan complete · Last updated: December 2026*

Use this runbook when a model or prompt version must stop serving: labels have drifted, a new version misbehaves, or the pinned model is unavailable. Every model and prompt version in PSI is pinned, every label records the version that produced it, and Cloud Run keeps earlier revisions, so rolling back is a release-record change for the classifier and a traffic change for the other agents, never a rebuild ([Deployment strategy](../10-deployment-strategy.md#rolling-out-and-rolling-back)).

## When to use

| Trigger | Typical cause |
| --- | --- |
| Drift check breach: agreement more than 0.05 below the gate score | Silent label drift; a provider-side change; a shift in how people write |
| Invalid output spike after a release | A new prompt or model version that breaks the output contract |
| Canary shadow labels disagree with current labels beyond what the gate predicted | A new classifier version that passed the gate but behaves differently on live data |
| `model_unavailable` | The pinned model is unavailable at its endpoint |
| A rise in critic false positives or editor send-backs after a release | A new writer or critic version |

## Rules that always hold

- The orchestrator never swaps models on its own; a person decides.
- Only a version that holds a current gate pass for the same job may serve ([Evaluation plan](../07-evaluation-plan.md)).
- Model versions are exact, never aliases.
- A global endpoint is used only with the client's written sign-off, and only for online calls; the classifier's batch labelling cannot use it ([ADR 0003](../adr/0003-claude-on-vertex-tiered-by-job.md)).
- Approved reports are never re-run.

## Steps for the classifier

1. **Confirm the problem.** Compare the drift-check agreement, invalid rate and label shares for the current version with the previous one on the model-quality dashboard.
2. **If a new version is still a candidate**, it writes only shadow rows that no metric reads. Mark it `rejected` through the release pipeline; the shadow copies stop at the next daily task, and nothing in any report changes.
3. **If the new version was promoted**, the labelling version is set by the release record, not by Cloud Run traffic, so the rollback is a release-record change. Promote the last good version again through the release pipeline: it is recorded as `promoting` and labels the days since it was retired, then becomes `current` when its coverage is complete, and the bad version is retired ([Classifier](../agents/classifier.md#canary-and-promotion)). Rows that already exist are skipped, so only the missing days need labelling.
4. **Keep reports off the bad labels.** Until the good version is `current` again, snapshots would pin the bad one. If a report day falls before then, the platform engineer places the watch on hold from the console, with the same effect as a drift hold: collection and labelling continue, and no report run opens. The bad version's rows stay in the table, keyed by `model_version` and `prompt_version`, but no metric reads them once the good version is current.
5. **If the fault was in code rather than in the bundle or model**, also route the classifier's traffic back to its last good revision:

   ```text
   gcloud run services update-traffic classifier --to-revisions=<last good revision>=100 --region=asia-southeast1 --project=<prod project>
   ```

6. **A watch on drift hold** stays on hold until a fix passes the release gate. Collection and labelling continue during the hold; no report run opens. When the hold lifts, the editor may request a late run for the held period.

## Steps for the analyst, writer or critic

1. Route the agent's traffic back to its last good revision, with the command in step 5 above and the agent's service name. The analyst's, writer's and critic's prompts and model versions ship inside their images, so a traffic change rolls them back.
2. If a report run failed because of the bad version, re-run it from its snapshot after the rollback ([Report day](report-day.md)).
3. If the critic was rolled back, check the planted-error results of the version now serving; the critic must catch every planted error.

## When the pinned model is unavailable

1. Check whether the outage is short. If it will clear before the next checkpoint, wait.
2. If not, switch the job to a fallback that holds a current gate pass for the same job: another pinned version, or the evaluated Gemini model scored in the bake-off ([System design](../02-system-design.md)). The switch is a configuration change through the pipeline, not a hand edit.
3. If no qualified fallback exists, the run waits or fails and is re-run later; the editor tells the client the report is late.

## If a bad version fed an approved report

Approved reports are not re-run. The development lead and the editor decide whether the client needs a correction. Any correction is a new report version issued by the editor, stating what changed and why. The relabelled period feeds later reports' trend series.

## After the rollback

- Record the trigger, the versions involved, the period affected and whether any approved report needed a correction.
- Add the failure to the release gate or the fixtures before the version is tried again.
- A drift breach is tracked under [R-18](../risk-register.md); a model availability problem under [R-11](../risk-register.md).

## Related documents

- [Evaluation plan](../07-evaluation-plan.md)
- [Classifier](../agents/classifier.md)
- [Deployment strategy](../10-deployment-strategy.md)
- [ADR 0003: Claude models on Vertex AI, tiered by job](../adr/0003-claude-on-vertex-tiered-by-job.md)
- [Report day](report-day.md)
- [Batch job failure](batch-job-failure.md)
- [SLOs and observability](../12-slos-and-observability.md)
