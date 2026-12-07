# ADR 0003: Claude models on Vertex AI, tiered by job

*Status: Development in progress · Not yet deployed · Deployment plan complete · Last updated: December 2026*

**Decision status:** Accepted, December 2026

PSI matches each model to its job: Claude Haiku 5.5 labels every mention in batch, Claude Opus 5.5 builds watches, analyses and writes, and Claude Sonnet 5.5 critiques the writer's draft. All calls go through Vertex AI, inside the same Google Cloud contract and perimeter as the data. At the planning volume this costs US$6.25 a week per watch in tokens, and the Phase 1 bake-off against Gemini decides the final model for each job.

## Context

PSI's model work splits into jobs with very different shapes.

| Job | Volume | What goes wrong if the model is weak |
| --- | --- | --- |
| Labelling | Every retained mention, every day; about 97% of all tokens | Labels below the human ceiling, missed sarcasm, wrong aspect |
| Watch building | Once per new watch | Keywords or Boolean query that miss or over-match (R-06) |
| Analysis | One run per report day, about 400,000 tokens in across its tool loop | Spikes tied to the wrong event, weak clusters, poor quotes |
| Writing | Up to three drafts per run, about 45,000 tokens in each | Words that reach the client read badly or overstate |
| Critique | Up to three rounds per run, about 35,000 tokens in each | A wrong number, quote or claim passes to the editor |

Labelling is volume-bound, so price per token dominates. The report crew is volume-independent, so quality dominates. A single model cannot be both the cheapest and the strongest.

Hosting adds two constraints: model calls stay inside the Google Cloud contract and perimeter chosen in [ADR 0002](0002-google-cloud-asia-southeast1-via-mygovcloud.md), and each model must be offered in asia-southeast1 unless the client signs off the global endpoint in writing, which is possible for online calls only: Vertex AI batch jobs do not support the global endpoint.

## Decision

| Job | Agent | Model | List price per 1M tokens (in / out) | Planning cost |
| --- | --- | --- | --- | --- |
| Labelling | Classifier | Claude Haiku 5.5, Vertex AI Batch, 50 mentions per request | US$0.05 / US$0.25 batch; US$0.10 / US$0.50 standard | US$2.37 a week at 100,000 mentions |
| Cluster naming | Analyst | Claude Haiku 5.5 | US$0.10 / US$0.50 | About US$0.01 a run |
| Watch building | Watch builder | Claude Opus 5.5 | US$4 / US$20 | Per new watch; outside the weekly figures |
| Analysis | Analyst | Claude Opus 5.5 | US$4 / US$20 | US$2.42 a run |
| Writing | Writer | Claude Opus 5.5 | US$4 / US$20 | US$1.12 a run |
| Critique | Critic | Claude Sonnet 5.5 | US$2 / US$10 | US$0.33 a run |

Prices are Anthropic list prices. Google Cloud regional endpoints carry a 10% premium over global, and every planning cost above includes it. The report crew costs US$3.89 a week; with labelling, one watch costs US$6.25 a week, US$27.10 (RM 111) a month, at the planning volume.

Rules that go with the decision:

1. **Vertex AI only.** Every model call goes through Vertex AI under Google Cloud's enterprise terms, inside the VPC Service Controls perimeter. Batch jobs read from and write to BigQuery; a project runs 4 concurrent batch requests by default.
2. **The critic is a different model from the writer.** A second model does not share the writer's exact blind spots. Its checks are grounded in tools: numbers against the snapshot, quotes by `mention_id`, claims against the policy KB.
3. **Fixed classifier settings.** Output is schema-validated JSON with short codes, at low reasoning effort. Model, prompt and settings are fixed per version, and `model_version` and `prompt_version` are stored on every row.
4. **Region per model.** Availability in asia-southeast1 is confirmed per model at go-live. A model not offered there uses the global endpoint only with the client's written sign-off, and only for online calls; the labelling model must be offered in the region (R-11).
5. **Gemini is the evaluated fallback.** Gemini models on Vertex AI are scored on the same gold set. The Phase 1 bake-off scores Claude and Gemini per job on the held-out set, and the winner per job is written into the [system design](../02-system-design.md).
6. **A model change is a configuration change.** It must pass the release gate; a new classifier version first labels a seeded 10% of requests as shadow rows, and takes over only after the gate.

## Alternatives considered

### One model for every job

One model would mean one prompt style, one evaluation track and one availability check.

Rejected in both directions. **Opus for everything** puts the most expensive model on 97% of the tokens; Haiku costs 1/40 of Opus per token. In the token economics waterfall, a week of naive labelling with Opus (one mention per call, no pre-filter, standard API) costs US$3,212.00, and switching the model alone brings it to US$80.30. The critic would also become the same model as the writer.

**Haiku for everything** would trim the report crew, a fixed US$3.89 a week that is not where the money goes, and put the risk where words reach the client: eight headlines in house style, drivers tied to events, an analyst reasoning over a 400,000-token tool loop. If the bake-off shows Haiku is enough for a job, the configuration changes.

### Gemini only

Gemini runs first-party on Vertex AI, under the same contract and perimeter, so it meets every hosting constraint.

Not chosen as the sole model up front. The design and its costs are worked out against Claude's three tiers at published list prices, and Vertex AI batch for Claude reads from and writes to BigQuery. Picking one family before the bake-off would decide on assumption instead of on the gold set. Keeping Gemini as a scored fallback means either family can win any job, and a switch is a configuration change.

### Anthropic API directly

The same Claude models, at the same list prices, with the Anthropic Batch API.

Rejected. Model calls would leave the VPC Service Controls perimeter, and the residency approval would have to cover a further processor. Anthropic is not a CFA panel provider, so the contract would need its own procurement. Batch input and output would move through an export and import step instead of reading and writing BigQuery directly. The regional premium this route might avoid is already inside every PSI figure.

### Self-hosted open-weights LLM

Running an open-weights model in-region would keep every token inside PSI's own project, with no per-token fee, as [ADR 0004](0004-self-hosted-embeddings-and-reranker.md) does for embeddings.

Rejected. There is no evidence that an open-weights model reads Malay sarcasm and Manglish code-switching at the human ceiling; it would have to prove that on the same gold set. It also brings a GPU serving stack to size, run and patch for daily batches and report day, on a team with one platform engineer (R-28). The saving is capped at the token bill, US$27.10 (RM 111) a month per watch at planning volume, so it cannot pay for that work.

## Consequences

Positive:

- Of the token cost, only labelling (US$2.37 a week per watch at planning volume) grows with volume.
- The strongest model sits where words reach the client and where reasoning matters.
- One contract, one perimeter and one audit trail cover data and models.
- Every label traces to the model and prompt that made it.
- A model swap, including to Gemini, is a configuration change through the release gate (R-26).

Negative:

- Three models, plus the Gemini fallback, each need prompts, versions and evaluation runs.
- Every model must be offered in asia-southeast1, or, for online jobs only, the client must sign off the global endpoint (R-11), and regional endpoints cost 10% more than global.
- The analyst's Opus tool loop is most of the report-crew cost: US$2.42 of US$3.89 a run.
- Labelling depends on Vertex AI batch quota and its 24-hour window (R-23).

## How we will know it is working

| Check | Where it shows | Risk |
| --- | --- | --- |
| Each job's chosen model meets the release gate on the held-out set: sentiment alpha per language at or above the human ceiling, stance at or above the annotators' alpha, aspect macro-F1 of 0.80 or higher, sarcasm recall of 0.70 or higher | Phase 1 bake-off; every later model change | R-15, R-17 |
| Each Claude model offered in asia-southeast1, or a written sign-off on file | Phase 0 check, confirmed at go-live | R-11 |
| No approved report with a number that fails recomputation, a quote not found by `mention_id`, or an identifiable quote | Critic result, every report | R-13, R-19 |
| No watch more than 0.05 below its gate score | Weekly drift check | R-18 |
| Editor send-backs and edits flat or falling per watch | Editor console log, weekly | R-29 |
| Token spend per run within the planning figures, recomputed from measured volumes | Monthly cost review | NFR-7 |

## Related documents

- [System design](../02-system-design.md)
- [Token economics](../09-token-economics.md)
- [Evaluation plan](../07-evaluation-plan.md)
- [Agents overview](../agents/README.md), [Classifier](../agents/classifier.md), [Analyst](../agents/analyst.md), [Writer](../agents/writer.md), [Critic](../agents/critic.md), [Watch builder](../agents/watch-builder.md)
- [PRD](../01-prd.md): NFR-1, NFR-7, D-5
- [Risk register](../risk-register.md): R-11, R-13, R-15, R-17, R-18, R-19, R-23, R-26, R-28, R-29
- [Roadmap](../roadmap.md): Phase 1 bake-off
- [Model rollback runbook](../runbooks/model-rollback.md)
- [ADR 0002: Google Cloud in asia-southeast1 via MyGovCloud](0002-google-cloud-asia-southeast1-via-mygovcloud.md)
- [ADR 0004: Self-hosted embeddings and reranker](0004-self-hosted-embeddings-and-reranker.md)
- [ADR 0008: Batch labelling, 50 mentions per request](0008-batch-labelling-50-per-request.md)

## Sources

- Claude pricing: https://platform.claude.com/docs/en/about-claude/pricing
- Vertex AI batch for Claude: https://docs.cloud.google.com/vertex-ai/generative-ai/docs/partner-models/claude/batch
- MyGovCloud CFA providers (Bernama): https://www.bernama.com/en/general/news.php?id=2079174
