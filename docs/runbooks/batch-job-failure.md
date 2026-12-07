# Runbook: batch job failure

*Status: Development in progress · Not yet deployed · Deployment plan complete · Last updated: December 2026*

Use this runbook when a daily labelling batch job fails, returns invalid output, or has not finished in time. Labelling runs as Vertex AI batch jobs of 50-mention requests ([ADR 0008](../adr/0008-batch-labelling-50-per-request.md)); most failures are absorbed automatically by a retry ladder, and report day never waits on a batch job, because catch-up labels the remainder through the standard API until 08:00 MYT.

## When to use

| Alert or sign | Meaning |
| --- | --- |
| Batch job failed | A whole job ended in failure |
| Batch job late | Sunday's labelling job has not finished by 07:00 MYT on Monday, or any job is still running near the next daily cut |
| Invalid output spike | The first-attempt invalid rate is above twice its trailing 28-day median |
| Batch job waiting past its slot | The queue is full: a project runs at most 4 concurrent batch requests by default ([Vertex AI batch for Claude](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/partner-models/claude/batch)) |
| Mentions unlabelled after catch-up | Some mentions will be excluded from a report and stated in its coverage box |

## What happens automatically

Every request's output is written only if all 50 items pass the schema and the mention ids match the input exactly; otherwise the whole request moves down this ladder ([Classifier](../agents/classifier.md)):

| Step | What happens |
| --- | --- |
| 1. Retry | The request is retried once in a follow-up batch job |
| 2. Split | Still invalid: it is split into five requests of 10 in the next follow-up job |
| 3. Catch-up | Still unlabelled when the report run opens: `classify_catchup` labels it through the standard API |
| 4. Stated | Still unlabelled at 08:00 MYT on report day: excluded from figures and stated in the coverage box |

The orchestrator keeps at most 4 jobs running, reserves one slot for retries when three or more watches are active, and submits the watch with the earliest next report day first.

## Steps

1. **Find the run.** In `run_status` for the daily execution (`d-<watch_id>-<yyyymmdd>`), read each job's state, its request counts by rung, and any failure reason.
2. **Decide what kind of failure it is.**

| Kind | Sign | Action |
| --- | --- | --- |
| Whole job failed on a platform error | Job state failed with a service or quota error | Let the automatic retry run. If the retry also fails, check Vertex AI service health and the project's quota; when it clears, the follow-up job runs from the queue. |
| Queue full | Jobs waiting past their slot | Usually a spike or a stuck job. Check for a job that has run unusually long; if it has, it is cancelled by the next report day's catch-up anyway. Do not raise the concurrency in prod by hand. |
| Many invalid requests | Invalid rate spike, often one reason code | Look at the reason codes in the classifier's metrics. A schema or id-mismatch surge after a release points to the new prompt or model version: follow [Model rollback](model-rollback.md). A surge on one language points to unusual input; record examples by `mention_id` for the platform team. |
| `model_unavailable` | Requests refused because the pinned model is unavailable | The orchestrator never swaps models. Follow [Model rollback](model-rollback.md) to move to a fallback that holds a current gate pass. |
| Job late before report day | Sunday's job running at 07:00 Monday | No action needed. `classify_catchup` cancels the outstanding job and labels what is left until 08:00. |

3. **Check the cost.** Catch-up is billed at standard prices. Even a whole day labelled this way adds at most US$0.34 a week at the planning volume ([Token economics](../09-token-economics.md)); a much higher figure means a larger backlog than one day, which needs a look at the cause.
4. **Tell the editor** if mentions will be unlabelled at report time. The coverage box states the count automatically; the editor should hear it from you first if it is large.

## What never to do

- Never write labels by hand, or from any path other than `write_classifications`.
- Never switch the classifier to a model or prompt version that has not passed the release gate.
- Never resubmit a job by hand while the orchestrator still tracks it; a retried step polls the existing job instead of submitting another.

## After the incident

- Record the cause, the rung at which requests recovered, and the count left unlabelled.
- If the cause was a release, add a fixture for it before the next release.
- Two or more weeks below [SLO-2](../12-slos-and-observability.md#service-level-objectives) triggers a review of batch staggering and request size.

## Related documents

- [Classifier](../agents/classifier.md)
- [Orchestrator](../agents/orchestrator.md)
- [ADR 0008: Batch labelling, 50 mentions per request](../adr/0008-batch-labelling-50-per-request.md)
- [Report day](report-day.md)
- [Model rollback](model-rollback.md)
- [SLOs and observability](../12-slos-and-observability.md)

## Sources

- [Vertex AI batch predictions for Claude](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/partner-models/claude/batch)
