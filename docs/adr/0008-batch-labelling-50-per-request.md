# ADR 0008: Batch labelling, 50 mentions per request

*Status: Development in progress · Not yet deployed · Deployment plan complete · Last updated: December 2026*

**Decision status:** Accepted, December 2026

The classifier labels mentions daily through Vertex AI Batch, 50 mentions per request, with the 30 nearest gold-set examples in each request. At the planning volume of 100,000 mentions a week, labelling costs US$2.37 a week against US$3,212.00 for the naive design, about 1,355× lower (from rounded figures). On report day, final-day mentions still in a batch are labelled through the standard API, which adds at most US$0.34 a week.

## Context

Labelling is about 97% of all PSI tokens at planning volume, so how it is called sets the cost of the system. At 100,000 mentions a week, it means 1,600 requests and 19.04M input plus 4.80M output tokens a week (planning figures).

Each request carries a large fixed part: about 3,000 tokens of instructions, label definitions and glossary, plus 30 examples × 130 tokens = 3,900 tokens. A mention itself is about 100 tokens in and 60 out. Paying the fixed part once per mention would dwarf the mentions.

Reports are weekly or monthly. Nothing reads a label within minutes of a post being written; spike alerts (Phase 3) come from Meltwater streaming, not from labels. Labels must be ready by 07:00 MYT on report day, and the draft by 10:00 MYT (NFR-2).

Vertex AI runs Claude batch jobs that read from BigQuery or Cloud Storage and write to either, with a default of 4 concurrent batch requests per project.

## Decision

1. **Model.** Claude Haiku 5.5 labels every retained mention ([ADR 0003](0003-claude-on-vertex-tiered-by-job.md)).
2. **Request shape.** 50 mentions per request. The packet is about 3,000 fixed tokens, 3,900 tokens of examples and 5,000 tokens of mentions, so about 12,000 in and 3,000 out. Fixed parts come first.
3. **Examples.** Each request gets the 30 gold-set examples nearest in meaning to its mentions, drawn only from the few-shot pool (1,000 items at launch) ([RAG and context](../06-rag-and-context.md)).
4. **Output.** Schema-validated JSON with short codes, at low reasoning effort; model, prompt and settings are fixed per version. A request's output is written only when all 50 items validate and its mention ids match the input exactly; otherwise the whole request is retried. A mention is never labelled twice by the same version.
5. **Cadence.** Each day, after hygiene, the classifier submits the day's retained mentions for a watch as one Vertex AI batch job, which returns within its 24-hour window. Input and output stay in BigQuery.
6. **Quota.** Because a project runs 4 concurrent batch requests by default, the orchestrator staggers submissions across watches. Evaluation and bake-off jobs run in the staging project, which has its own quota.
7. **Catch-up.** On report day, final-day mentions still in a batch are labelled through the standard API at full price, so every retained mention in the snapshot carries a current-version label before the analyst starts (FR-9), apart from any that catch-up cannot finish by 08:00 MYT, which are excluded and stated. At planning volume this adds at most US$0.34 a week.
8. **Retries.** Failed or invalid requests are resubmitted once in a follow-up batch job, then split into five requests of 10. Anything still unlabelled when the run opens goes to the standard-API catch-up; anything the catch-up cannot finish is stated in the completeness check, never filled silently.

The cost path, per week at 100,000 mentions (planning figures):

| Step | Labelling cost a week |
| --- | --- |
| Naive: Opus 5.5, one mention per call, no pre-filter, standard API | US$3,212.00 |
| Switch to Haiku 5.5 | US$80.30 |
| 50 mentions per request | US$5.92 |
| Batch API (50% off) | US$2.96 |
| Pre-filter removes 20% | US$2.37 |

The largest single saving after the model choice is batching: about 6,900 fixed tokens are paid once per 50 mentions instead of once per mention.

## Alternatives considered

| Alternative | What it offers | Why rejected |
| --- | --- | --- |
| One mention per request | Simplest prompt; a failure affects one mention; examples chosen per mention | The fixed prefix is paid per mention. On Haiku at standard prices, before pre-filter, it is US$80.30 a week against US$5.92 for 50 per request. Prompt caching would cut the fixed part, but examples differ per mention, so much of the prefix would not cache. |
| Real-time streaming classification | Labels within seconds of a post | Standard API prices are double the batch prices, so the batch step alone halves the bill (US$5.92 to US$2.96). There is no reader for a real-time label: reports are weekly or monthly, and spike alerts use the Meltwater stream. |
| Larger batches, such as 200 per request | Fixed prefix spread further | The saving shrinks with each step, while costs grow: a much longer response is more likely to break the schema; one failure retries four times as many mentions; and 30 examples chosen for 200 mentions fit each mention less well, which weakens sarcasm and aspect cues (R-17). 50 keeps the packet near 12,000 tokens. |
| Fine-tuning a small classifier | Lowest cost per mention; no prompt; fully self-hosted | Needs far more labels than PSI has at launch. Mozetič et al. found about 20,000 high-quality annotations give reasonable performance; the gold set starts at 1,500 across four languages, growing by about 100 a week. It would also need retraining for each new watch's aspects. Revisit when the gold set is large enough to train and still hold out a test set. |
| Labelling everything on report day | No daily jobs | Puts a week of labelling between 07:00 and 10:00 MYT, which a 24-hour batch window cannot meet and the standard API would meet only at double the price. |

## Consequences

Positive:

- Labelling at planning volume is US$2.37 a week, and the total for one watch is US$6.25 a week (US$27.10, RM 111 a month).
- Report day finalises a week of labelling rather than starting it.
- Fixed model, prompt and settings per version, plus one row per mention per version, make labels reproducible and comparable.
- Short-code output leaves no room for free text to pass through from a comment (R-20).

Negative:

- Report day depends on batch completion. A job using its whole 24-hour window, or a full quota, leaves mentions for the catch-up (R-23).
- The catch-up is bounded only for final-day mentions. If more than one day is outstanding, it costs more, and anything left is stated as a gap.
- The all-or-nothing rule per request means one malformed item retries 49 good ones.
- With several watches, staggering under a quota of 4 concurrent requests is a scheduling concern the orchestrator owns.
- A viral spike raises batch run time before it raises cost: at 400,000 a week, labelling is US$9.47 a week (R-22).

## How we will know it is working

| Check | Expected | Linked to |
| --- | --- | --- |
| Daily batch jobs complete before 07:00 MYT on report day | All but the final day's job | NFR-2, R-23 |
| Standard-API catch-up spend per run | At most US$0.34 a week at planning volume | NFR-7, R-23 |
| Labelling tokens per week, measured against plan | Near 19.04M in and 4.80M out at 100,000 mentions | [Token economics](../09-token-economics.md), R-27 |
| Schema-validation failure and retry rate per job | Low and stable; a rise is investigated | R-20 |
| Release gate on the held-out set, per language | Sentiment alpha at or above the human ceiling; aspect macro-F1 ≥ 0.80; sarcasm recall ≥ 0.70 | NFR-1, [Evaluation plan](../07-evaluation-plan.md), R-15, R-17 |
| Weekly drift check, 100 random labels | Not more than 0.05 below the gate score | FR-10, R-18 |

## Related documents

- [Classifier agent](../agents/classifier.md), [Orchestrator agent](../agents/orchestrator.md)
- [RAG and context](../06-rag-and-context.md), [Token economics](../09-token-economics.md)
- [Evaluation plan](../07-evaluation-plan.md), [Annotation guidelines](../08-annotation-guidelines.md)
- [Batch job failure runbook](../runbooks/batch-job-failure.md), [Risk register](../risk-register.md)
- [ADR 0003](0003-claude-on-vertex-tiered-by-job.md), [ADR 0007](0007-deterministic-orchestrator-and-hygiene.md)

## Sources

- Claude pricing: https://platform.claude.com/docs/en/about-claude/pricing
- Vertex AI batch for Claude: https://docs.cloud.google.com/vertex-ai/generative-ai/docs/partner-models/claude/batch
- Mozetič et al. 2016: https://pmc.ncbi.nlm.nih.gov/articles/PMC4858191
