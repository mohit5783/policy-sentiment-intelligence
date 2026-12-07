# Deployment strategy

*Status: Development in progress · Not yet deployed · Deployment plan complete · Last updated: December 2026*

PSI deploys to Google Cloud in asia-southeast1 (Singapore), with every resource defined in Terraform and every service shipped as a container image promoted by digest from dev to staging to prod. Every step from a merged change to production runs in the pipeline, with one human approval and no hand-run deployment, and no change that affects labels, retrieval or figures reaches production without passing the release gate. This plan is complete; nothing is deployed yet.

## Contents

- [Principles](#principles)
- [Environments](#environments)
- [Infrastructure as code](#infrastructure-as-code)
- [Build and release pipeline](#build-and-release-pipeline)
- [What each kind of change must pass](#what-each-kind-of-change-must-pass)
- [Rolling out and rolling back](#rolling-out-and-rolling-back)
- [Data stores](#data-stores)
- [Configuration and secrets](#configuration-and-secrets)
- [Backup and recovery](#backup-and-recovery)
- [Go-live checklist](#go-live-checklist)
- [Moving to a Malaysian region](#moving-to-a-malaysian-region)
- [Cost guardrails](#cost-guardrails)
- [Related documents](#related-documents)
- [Sources](#sources)

## Principles

| Principle | What it means in practice |
| --- | --- |
| Everything in code | Projects, network, perimeter, IAM, stores, services, workflows, schedules, alerts and budgets are Terraform. A console change is drift and is reverted. |
| One image, promoted | An image is built once, referenced by digest, and the same digest moves dev → staging → prod. Nothing is rebuilt for production. |
| One region | Every resource is pinned to asia-southeast1 by an organisation policy and checked in CI ([ADR 0002](adr/0002-google-cloud-asia-southeast1-via-mygovcloud.md)). |
| Gates before traffic | A change that can alter labels, retrieval or figures passes its gate in staging before prod sees it ([Evaluation plan](07-evaluation-plan.md)). |
| Least privilege | One service account per service, granted only its MCP tools, tables and secrets ([MCP tools](05-mcp-tools.md)). |
| Report days are protected | No routine production deploy runs while a report run can be open. |

## Environments

Three Google Cloud projects, each with its own VPC Service Controls perimeter, all built from the same Terraform modules with different variables ([Architecture](03-architecture.md#deployment-view)).

| Project | Purpose | Data held | Who can deploy |
| --- | --- | --- | --- |
| dev | Building and testing services | Recorded fixtures only; no collected mentions | The pipeline, on every merge |
| staging | Release-gate runs, the model bake-off, evaluation batch jobs, report-day rehearsals | The gold set and the copies evaluation needs | The pipeline, after dev tests pass |
| prod | Live watches | All collected data | The pipeline, after staging gates pass and the development lead approves |

Evaluation batch jobs run in staging, so they never use prod's batch quota of 4 concurrent requests per project ([Vertex AI batch for Claude](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/partner-models/claude/batch)).

## Infrastructure as code

```text
infra/
  modules/
    project/          # project, APIs, organisation policy (resource locations)
    network/          # VPC, agent subnet (no internet route), egress subnet + Cloud NAT, private DNS .internal
    perimeter/        # VPC Service Controls around BigQuery, Cloud Storage, Vertex AI
    data/             # BigQuery datasets psi and psi_staging; buckets psi-<env>-raw, psi-<env>-docs; Cloud SQL psi
    services/         # Cloud Run services and jobs, one module call per unit, image by digest
    orchestration/    # Cloud Workflows (daily-cycle, owned-cycle, report-run, watch-draft) and Cloud Scheduler jobs
    identity/         # one service account per unit; per-tool MCP grants; IAP and SSO for the editor console
    secrets/          # Secret Manager entries (Meltwater token, hash salt), access bindings only
    observability/    # log sinks, metrics, dashboards, alert policies, billing budget
  envs/
    dev.tfvars
    staging.tfvars
    prod.tfvars
```

- **State.** Each environment keeps its Terraform state in its own versioned Cloud Storage bucket, in the same region.
- **Plan and apply.** The pipeline runs `terraform plan` on every infrastructure change; a person reviews the plan; the pipeline applies it. No one applies from a laptop.
- **Region guard.** The organisation policy constraint `gcp.resourceLocations` limits every project to asia-southeast1, and a CI check fails any plan that names another location.
- **Drift.** A scheduled plan runs nightly against prod; any difference opens an issue for the platform engineer.

## Build and release pipeline

```mermaid
flowchart LR
    M["Merge to main"] --> B["Cloud Build:<br/>lint, unit and contract tests"]
    B --> I["Build images,<br/>scan, push by digest<br/>to Artifact Registry"]
    I --> D["Deploy to dev;<br/>fixture tests"]
    D --> S["Promote digest to staging;<br/>integration tests"]
    S --> G{"Change affects labels,<br/>retrieval or figures?"}
    G -- "yes" --> RG["Release gate and<br/>report-day rehearsal"]
    G -- "no" --> AP["Development lead approves"]
    RG --> AP
    AP --> P["Promote digest to prod<br/>in a deploy window"]
```

Notice that prod receives the exact image digest that passed staging; nothing is rebuilt on the way.

1. **Tests.** Unit tests, the recorded-fixture tests for each agent, contract tests for every A2A card and MCP tool schema (including the check that no tool returns a handle, display name, profile URL or user id), and metric fixture tests with hand-computed values.
2. **Images.** Built once, scanned for known vulnerabilities, stored in Artifact Registry and deployed by digest. Model weights for `retrieval-models` and the `embed` job are baked into their images and pinned by checksum.
3. **dev.** Deploy, then run the fixture suite end to end: a daily cycle and a report run on recorded data.
4. **staging.** Promote the same digests; run integration tests against staging stores, the perimeter tests (calls from outside to BigQuery, Cloud Storage and Vertex AI are refused), and the IAM deny tests for each service account.
5. **Gates.** Changes that can alter labels, retrieval or figures pass the release gate in staging ([below](#what-each-kind-of-change-must-pass)).
6. **Approval and prod.** The development lead approves, and the pipeline promotes the digests to prod inside a deploy window.

Google documents deploying A2A agents to Cloud Run with IAM authentication, which is the pattern every agent service follows ([Deploy A2A agents to Cloud Run](https://docs.cloud.google.com/run/docs/deploy-a2a-agents)).

## What each kind of change must pass

| Change | Gate before prod | Evidence kept |
| --- | --- | --- |
| Service code with no effect on labels or figures | Tests in dev and staging | Pipeline record |
| Classifier model version, prompt, label definitions, glossary, or watch memory reaching the prompt | Release gate on the held-out set; then a 10% canary in prod writing shadow rows | Gate record with `model_version` and `prompt_version` ([Evaluation plan](07-evaluation-plan.md)) |
| Analyst, writer or critic model or prompt | Replayed snapshots with the hard checks; planted-error tests for the critic | Gate record |
| `hygiene_version` | Replay over recent snapshots; effect on the share set aside and on net sentiment recorded | Replay report ([ADR 0007](adr/0007-deterministic-orchestrator-and-hygiene.md)) |
| Named metric (`metric_version`) | Fixture tests with hand-computed values; old versions kept so past snapshots recompute | Test record ([ADR 0005](adr/0005-rag-never-counts.md)) |
| Embedding model or reranker | Re-embedding side by side; retrieval evaluation and the classifier gate on the new vectors | Gate record ([RAG and context](06-rag-and-context.md#embedding-pipeline)) |
| A2A card or MCP tool schema | Contract tests in staging; unsigned or unregistered cards and connections without mutual TLS are refused | Test record |
| Terraform | Reviewed plan; region check | Plan file |
| Watch config | Not a deployment: watch builder draft, editor approval, admin activation ([PRD](01-prd.md)) | Config version |

## Rolling out and rolling back

**Deploy windows.** Routine production deploys run Tuesday to Thursday, 14:00 to 17:00 MYT, never on a report day and never while a run is open. An urgent fix outside the window needs the development lead's approval and a note to the editor.

| Unit | Rollout | Rollback |
| --- | --- | --- |
| Classifier (new model or prompt version) | The new version is recorded as a candidate in the release record; every daily labelling job also labels a seeded 10% of its requests with it, as shadow rows that no metric reads. It becomes the labelling version only after the gate result is confirmed on live data | Change the release record back to the previous version; shadow rows are ignored by design ([Model rollback](runbooks/model-rollback.md)) |
| Other agents and MCP servers | New revision deployed with no traffic, smoke-tested on its revision URL, then moved to 100% | Route traffic back to the previous revision |
| Jobs and workflows | Next scheduled execution uses the new version | Redeploy the previous digest or workflow revision |
| Infrastructure | Terraform apply of the reviewed plan | Apply the previous configuration from version control |

Cloud Run keeps earlier revisions, so a rollback is a traffic change to the last good revision, not a rebuild.

## Data stores

| Store | Provisioning | Protection |
| --- | --- | --- |
| BigQuery dataset `psi` | asia-southeast1; tables partitioned and clustered as in the [Data model](04-data-model.md) | Append-only writes through MCP tools; time travel for recent changes; snapshots pinned per run |
| BigQuery dataset `psi_staging` | asia-southeast1 | Partitions expire after 30 days |
| Bucket `psi-<env>-raw` | asia-southeast1 | Write-once retention policy, set no longer than the shortest applicable licence or platform term |
| Bucket `psi-<env>-docs` | asia-southeast1 | Object versioning |
| Cloud SQL `psi` (schemas `vectors`, `policy`, `reports`, `ops`, `gold`) | asia-southeast1; private IP only; high availability in prod | Automated backups and point-in-time recovery |

## Configuration and secrets

- **Secrets.** The Meltwater token and the author-hash salt live in Secret Manager. The token is readable only by `meltwater-relay` and the Meltwater collector; the salt only by the ingest service accounts. One salt per environment; changing it is a planned migration, never a routine rotation ([ADR 0009](adr/0009-aggregate-only-reporting.md)).
- **Configuration.** Per-environment settings (model versions, endpoints, schedules, thresholds) are Terraform variables or files in the image, never edited in place.
- **Pinned models.** Model versions are exact, never aliases, and change only through the gates above.
- **Watches are data.** Watch configs, approvals and watch memory are rows, changed through the editor console, not deployments.

## Backup and recovery

The raw bucket is the ground truth for collected data: mentions can be rebuilt from it by replaying the normaliser. Labels and hygiene scores cannot be rebuilt exactly, because a model run again does not return byte-identical labels. The tables that figures depend on are therefore copied: a daily BigQuery table snapshot of `classifications`, `hygiene_flags`, `runs`, `snapshots`, `daily_aggregates` and `watch_configs`, kept for the retention period counsel sets ([Data model](04-data-model.md#retention-per-store)). BigQuery time travel covers at most the last seven days on top of that.

| Failure | Recovery | Effect on reports |
| --- | --- | --- |
| A bad write or table change in BigQuery | Time travel within seven days; otherwise restore from the daily table snapshot; mentions can also be rebuilt from the raw bucket | None for approved reports: their figures recompute from the restored tables, and each keeps its findings pack |
| Cloud SQL corruption or bad migration | Point-in-time recovery to before the change | Vectors can also be rebuilt from the warehouse by the `embed` job |
| A failed or partial run | Re-run from the same `run_id` and `snapshot_id` ([Report day](runbooks/report-day.md)) | The draft may miss 10:00 MYT; the editor is told |
| Zonal failure | Cloud Run and Cloud SQL high availability within the region | None expected |
| Regional outage | Wait for the region; no cross-region failover without the client's written residency approval | Reports are late; the editor tells the client |

Recovery is rehearsed in staging before go-live: a Cloud SQL point-in-time restore and a warehouse rebuild of one week from the raw bucket.

## Go-live checklist

The first live watch goes live only when every item is true ([Roadmap](roadmap.md)).

- [ ] Meltwater API and MCP package in place; Malaysian coverage confirmed in writing; gaps recorded for the coverage box.
- [ ] Residency approved in writing by the client and JDN for asia-southeast1.
- [ ] Counsel's sign-off received.
- [ ] Each model's availability in asia-southeast1 confirmed; any global endpoint use, for online calls only, signed off by the client in writing.
- [ ] Release gate passed for the classifier; replay and planted-error tests passed for the report crew.
- [ ] Perimeter tests and IAM deny tests pass in prod.
- [ ] Billing budget alert set at the infrastructure allowance.
- [ ] Recovery rehearsed in staging.
- [ ] All four runbooks walked through, including a report-day rehearsal by a second person.
- [ ] A second person holds the editor role in SSO.

## Moving to a Malaysian region

Google describes its Malaysian cloud region as upcoming ([Google Malaysia blog](https://blog.google/intl/en-my/company-news/inside-google/google-investment-malaysia-digital-infrastructure-november-2026/)). When it opens, PSI moves:

1. Confirm that every service PSI uses, and each pinned model, is offered in the new region.
2. Build new projects in the new region from the same Terraform with a changed region variable, and update the location policy.
3. Copy data: BigQuery datasets, the buckets (keeping retention settings), and Cloud SQL through a cross-region replica that is then promoted.
4. Re-run the release gate and a report-day rehearsal in the new staging project.
5. Cut over between report days; run one report in parallel in both regions and compare figures.
6. Delete data in the old region after the comparison passes, under the retention rules.

If in-country hosting is required before Google's region opens, the same design deploys to AWS Asia Pacific (Malaysia) instead, with Claude on Amazon Bedrock and PostgreSQL on Amazon RDS ([Architecture](03-architecture.md#portability-the-aws-malaysia-fallback), [AWS Malaysia region](https://aws.amazon.com/blogs/aws/now-open-aws-asia-pacific-malaysia-region)).

## Cost guardrails

- A Google Cloud billing budget alert at the US$1,000 monthly infrastructure allowance ([Token economics](09-token-economics.md#infrastructure-and-other-costs)).
- Every Cloud Run service scales to zero and has a maximum instance count, so a fault cannot fan out into a large bill.
- Token spend is logged per run and compared with the planning figures ([SLOs and observability](12-slos-and-observability.md)).

## Related documents

- [ADR 0002: Google Cloud in asia-southeast1 via MyGovCloud](adr/0002-google-cloud-asia-southeast1-via-mygovcloud.md)
- [Architecture](03-architecture.md)
- [Data model](04-data-model.md)
- [Evaluation plan](07-evaluation-plan.md)
- [Security and threat model](11-security-and-threat-model.md)
- [SLOs and observability](12-slos-and-observability.md)
- [Roadmap](roadmap.md)
- [Runbooks: report day](runbooks/report-day.md), [batch job failure](runbooks/batch-job-failure.md), [Meltwater outage](runbooks/meltwater-outage.md), [model rollback](runbooks/model-rollback.md)

## Sources

- [Vertex AI batch predictions for Claude](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/partner-models/claude/batch)
- [Deploy A2A agents to Cloud Run](https://docs.cloud.google.com/run/docs/deploy-a2a-agents)
- [Google's upcoming Malaysia cloud region, Google Malaysia blog](https://blog.google/intl/en-my/company-news/inside-google/google-investment-malaysia-digital-infrastructure-november-2026/)
- [AWS Asia Pacific (Malaysia) Region](https://aws.amazon.com/blogs/aws/now-open-aws-asia-pacific-malaysia-region)
