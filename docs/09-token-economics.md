# Token economics

*Status: Development in progress · Not yet deployed · Deployment plan complete · Last updated: December 2026*

At the planning volume of 100,000 mentions a week, one watch costs about US$6.25 a week in model tokens: US$2.37 to label every mention and US$3.89 for the weekly report crew. That is about US$27.10 (RM 111) a month. Covering the same volume by hand would take about 56 people and RM 302,400 a month. Every figure here is a planning figure computed in code from the assumptions below, not a measured cost.

## Contents

- [Scope](#scope)
- [Assumptions](#assumptions)
- [Prices](#prices)
- [Labelling cost](#labelling-cost)
- [Report crew cost](#report-crew-cost)
- [Cost by volume](#cost-by-volume)
- [Where the savings come from](#where-the-savings-come-from)
- [Sensitivity](#sensitivity)
- [Infrastructure and other costs](#infrastructure-and-other-costs)
- [AI versus a manual team](#ai-versus-a-manual-team)
- [Why not label a sample by hand](#why-not-label-a-sample-by-hand)
- [Why a manual team would not be more accurate](#why-a-manual-team-would-not-be-more-accurate)
- [How cost is tracked](#how-cost-is-tracked)
- [Related documents](#related-documents)
- [Sources](#sources)

## Scope

| Included | Excluded, and where it is covered |
| --- | --- |
| Model tokens for labelling (classifier) and for the weekly report crew (analyst, writer, critic, cluster naming) | The Meltwater licence: needed by a manual team too, so it is left out of both sides of the comparison |
| The 10% regional-endpoint premium on every model call | Google Cloud infrastructure: a separate planning allowance ([below](#infrastructure-and-other-costs)) |
| The report-day catch-up bound | The watch builder: it runs once per new or changed watch, not weekly |
| | Prompt-caching savings: not counted, so the figures are conservative ([RAG and context](06-rag-and-context.md#prompt-caching)) |

## Assumptions

Every planning number used on this page. Items marked "planning" are replaced by measured values during Phase 0 and Phase 1, and this page is then recomputed from them ([Roadmap](roadmap.md)).

| Assumption | Value | Basis |
| --- | --- | --- |
| Mentions per watch per week | 100,000; sensitivity cases 25,000 and 400,000 | Planning; replaced by Meltwater volumes in Phase 0 |
| Share removed before labelling | 20% (duplicates, likely bots, off-topic) | Planning; measured in Phase 1 |
| Tokens per mention, in / out | 100 / 60 | Planning: comment, parent headline and metadata in; compact short-code JSON out ([Data model](04-data-model.md)) |
| Labelling request | 50 mentions; fixed prefix 3,000 tokens; 30 examples of 130 tokens (3,900) | Design ([ADR 0008](adr/0008-batch-labelling-50-per-request.md)) |
| Report crew per weekly run | Analyst 400,000 in / 30,000 out; writer 3 × 45,000 / 8,000; critic 3 × 35,000 / 3,000; cluster naming 40 × 2,500 / 150 | Planning upper bounds: three drafts and three critic rounds every week ([Agents](agents/README.md)) |
| Model prices | Anthropic list prices, December 2026; Batch API at 50%; plus 10% regional premium | [Claude pricing](https://platform.claude.com/docs/en/about-claude/pricing) |
| Exchange rate | RM 4.08 per US dollar | Mid-market, early December 2026 ([Wise](https://wise.com/us/currency-converter/usd-to-myr-rate)) |
| Weeks per month | 52 ÷ 12 = 4.33 | Arithmetic |
| Infrastructure | US$1,000 a month for up to three watches | Planning allowance; confirmed in the Google Cloud pricing calculator in Phase 0 |
| AI system staff | RM 30,000 a month for four people | Planning |
| Manual labelling speed | 60 seconds per mention | Anchored on 57 seconds per tweet for two labels ([arXiv 1801.05802](https://arxiv.org/pdf/1801.05802)) |
| Manual working pattern | 6 productive hours a day, 5 days a week; 10% double-coded; 1 supervisor per 10 coders; 2 analysts per watch | Planning |
| Manual pay | RM 4,500 a month × 1.2 for employer costs | Median data analyst pay ([AITraining2U](https://www.aitraining2u.com/blog/data-analyst-salary-malaysia-2026.html)); multiplier is planning |
| Sampling margins | 95% confidence, 50% share, simple random sample; cells of 6 aspects × 4 languages × 5 platforms | Standard formula |

## Prices

| Model | Used for | Input per 1M tokens | Output per 1M tokens |
| --- | --- | --- | --- |
| Claude Haiku 5.5, Batch API | Daily labelling | US$0.05 | US$0.25 |
| Claude Haiku 5.5, standard | Cluster naming; report-day catch-up | US$0.10 | US$0.50 |
| Claude Sonnet 5.5 | Critic | US$2 | US$10 |
| Claude Opus 5.5 | Analyst, writer, watch builder | US$4 | US$20 |

These are Anthropic's list prices ([Claude pricing](https://platform.claude.com/docs/en/about-claude/pricing)). Regional and multi-region endpoints on Google Cloud carry a 10% premium over global endpoints, and every cost on this page includes it. Embeddings and reranking run on self-hosted open models and carry no per-token fee ([ADR 0004](adr/0004-self-hosted-embeddings-and-reranker.md)).

## Labelling cost

One labelling request carries 50 mentions:

| Part | Tokens |
| --- | --- |
| Fixed prefix: label and aspect definitions, policy summary, slang glossary, watch memory | 3,000 in |
| 30 nearest gold-set examples | 3,900 in |
| 50 mentions at 100 tokens | 5,000 in |
| **Request total** | **11,900 in, 3,000 out** |

At Batch API prices with the regional premium, one request costs:

```latex
\big(11{,}900 \times 0.05 + 3{,}000 \times 0.25\big) \div 10^{6} \times 1.1 = \text{US\$}0.0014795
```

At the planning volume, 80,000 mentions a week remain after the pre-filter: 1,600 requests, 19.04 million input tokens and 4.80 million output tokens, or **US$2.37 a week**. Each request stays far below the 100,000-token threshold above which Anthropic's long-context pricing would apply.

**Report-day catch-up.** Mentions from the final day that are still waiting in a batch job are labelled through the standard API at full price, so the run never waits on the 24-hour batch window. Even if a whole day went this way, it would add at most **US$0.34 a week** at the planning volume ([ADR 0008](adr/0008-batch-labelling-50-per-request.md)).

## Report crew cost

The report crew runs once per weekly report. Its cost does not grow with volume, because it reads metric outputs and a few hundred retrieved comments, never the full week ([ADR 0005](adr/0005-rag-never-counts.md)).

| Agent | Model | Tokens per weekly run (in / out) | Cost per run |
| --- | --- | --- | --- |
| Analyst | Claude Opus 5.5 | 400,000 / 30,000 across its tool loop | US$2.42 |
| Writer | Claude Opus 5.5 | 3 drafts × 45,000 / 8,000 | US$1.12 |
| Critic | Claude Sonnet 5.5 | 3 rounds × 35,000 / 3,000 | US$0.33 |
| Cluster naming | Claude Haiku 5.5 | 40 clusters × 2,500 / 150 | About US$0.01 |
| **Report crew** | | | **US$3.89** |

The writer and critic figures assume the worst case every week: two rounds of fixes and a third draft. A draft that passes first time costs a third of those two lines.

## Cost by volume

| Mentions a week (one watch) | Labelling a week | Report crew a week | Total a week | Total a month |
| --- | --- | --- | --- | --- |
| 25,000 | US$0.59 | US$3.89 | US$4.48 | US$19.41 (RM 79) |
| 100,000 (planning volume) | US$2.37 | US$3.89 | US$6.25 | US$27.10 (RM 111) |
| 400,000 | US$9.47 | US$3.89 | US$13.36 | US$57.87 (RM 236) |

Totals are computed before rounding, so a row can differ from the sum of its rounded parts by one cent. About 97% of all tokens are labelling at the planning volume, but labelling is under half the cost, because it runs on the cheapest model at batch prices.

A viral event that quadruples volume adds about US$7 a week in tokens. At that scale cost is not the exposure; batch latency and the editor's reading load are ([Risk register](risk-register.md)).

## Where the savings come from

Labelling one watch's week at the planning volume, adding one design choice at a time:

| Design | Labelling cost a week |
| --- | --- |
| Naive: Claude Opus 5.5, one mention per call, no pre-filter, standard API | US$3,212.00 |
| Switch to Claude Haiku 5.5 | US$80.30 |
| 50 mentions per request | US$5.92 |
| Batch API, 50% off | US$2.96 |
| Pre-filter duplicates, likely bots and off-topic matches (20%) | US$2.37 |

Together the five choices make labelling about 1,355 times cheaper than the naive design (from the rounded figures).

- **Model tiering.** Haiku 5.5 costs one fortieth of Opus 5.5 per token. Opus is kept for the few calls whose words reach the client ([ADR 0003](adr/0003-claude-on-vertex-tiered-by-job.md)).
- **Batching 50 mentions per request.** The fixed instructions and retrieved examples (about 6,900 tokens) are paid once per 50 mentions instead of once per mention.
- **Batch API.** Labelling is not urgent within the day, so it runs as batch jobs at half price.
- **Pre-filtering.** Duplicates, likely bots and off-topic matches are removed by code before any model sees them ([Hygiene](agents/hygiene.md)).
- **Never label twice.** Each mention is labelled once per model version; daily runs touch only new mentions.
- **No LLM where code will do.** The orchestrator and hygiene use none; counting is SQL ([ADR 0007](adr/0007-deterministic-orchestrator-and-hygiene.md)).
- **Small context for writers.** The writer reads a findings pack of about 10,000 tokens, not the week's comments.
- **Prompt caching on standard calls.** Fixed context goes first, and a cache hit costs 0.05 (Opus, Sonnet) to 0.1 (Haiku) of the standard input price. Not counted above.
- **Self-hosted embeddings and reranker.** No per-token fee, and Cloud Run scales them to zero between runs.

## Sensitivity

How the weekly labelling cost at the planning volume (US$2.37) moves if one assumption changes, with everything else held. Computed with the same model as the tables above.

| If this changes | Labelling a week | Change |
| --- | --- | --- |
| Mentions twice as long (200 in / 120 out tokens) | US$4.13 | 1.74× |
| Standard API instead of Batch API | US$4.73 | 2.00× |
| No pre-filter | US$2.96 | 1.25× |
| 25 mentions per request instead of 50 | US$2.97 | 1.26× |
| 100 mentions per request instead of 50 | US$2.06 | 0.87× |
| 60 examples per request instead of 30 | US$2.71 | 1.14× |

No single assumption moves the weekly total by more than a few US dollars. Larger requests would save a little, but [ADR 0008](adr/0008-batch-labelling-50-per-request.md) records why 50 is kept: shorter outputs, cheaper retries and more relevant examples per request.

## Infrastructure and other costs

| Item | Planning figure | Basis |
| --- | --- | --- |
| Google Cloud (Cloud Run, Cloud Workflows, BigQuery, Cloud SQL, storage, logging, self-hosted models) | US$1,000 a month (about RM 4,080) for up to three watches | Planning allowance, confirmed in the Google Cloud pricing calculator in Phase 0; a billing budget alert is set at this figure |
| The system's own team: editor, platform engineer, two part-time annotators | RM 30,000 a month | Planning |
| Chinese and Tamil annotation | Per item, contracted native speakers (two per language) | A small planning cost outside the RM 30,000 figure |
| Watch builder | Per new or changed watch | Outside the weekly figures |
| Meltwater licence and API package | Per contract | Same for a manual team; excluded from the comparison |

## AI versus a manual team

Labelling 100,000 mentions a week by hand would take about 56 people per watch and cost about RM 302,400 a month. The AI system costs about RM 34,200 a month, its own staff included.

### What full manual coverage takes

A coder spends 60 seconds labelling one mention for sentiment, aspect, stance, emotion and sarcasm. Trusted crowd workers took 57 seconds per tweet for just two labels, sympathy and sentiment ([arXiv 1801.05802](https://arxiv.org/pdf/1801.05802)). Each coder labels for 6 productive hours a day, 5 days a week: 1,800 mentions a week. The same code-based pre-filter as the AI system removes 20% first, then 10% of the rest are double-coded for quality, with one supervisor per 10 coders and two analysts per watch to write the report. Pay is RM 4,500 a month, the median for a data analyst in Malaysia ([AITraining2U](https://www.aitraining2u.com/blog/data-analyst-salary-malaysia-2026.html)), times 1.2 for employer costs.

| Mentions a week (one watch) | Coders | Supervisors | Analysts | People | Cost a month |
| --- | --- | --- | --- | --- | --- |
| 25,000 | 13 | 2 | 2 | 17 | RM 91,800 |
| 100,000 | 49 | 5 | 2 | 56 | RM 302,400 |
| 400,000 | 196 | 20 | 2 | 218 | RM 1,177,200 |

### What the AI system costs

For one watch at 100,000 mentions a week, per month:

| Item | Cost a month |
| --- | --- |
| Model tokens | About RM 111 |
| Google Cloud infrastructure allowance (US$1,000, sized for up to three watches) | About RM 4,080 |
| The system's own team of four | RM 30,000 |
| **Total** | **About RM 34,200, roughly one ninth of the manual team** |

With three watches at the same volume, the AI system costs about RM 34,400 a month against about RM 907,200 for 168 people: roughly one twenty-sixth. Both AI totals exclude a small per-item cost for Chinese and Tamil annotation.

## Why not label a sample by hand

Two people could label a random 2,000 mentions a week. The overall figure would be reasonably precise, but the splits the client needs would not be.

| Cut of a 2,000-mention weekly sample | Mentions per cell | Margin of error (95%) |
| --- | --- | --- |
| Overall | 2,000 | ±2.2 points |
| Per day | 286 | ±5.8 points |
| Per aspect (6 aspects) | 333 | ±5.4 points |
| Aspect by language (24 cells) | 83 | ±10.7 points |
| Aspect by language by platform (120 cells) | 17 | ±24.0 points |

The AI system labels every mention, so even the finest cut averages about 667 labelled mentions (±3.8 points of sampling error). These margins cover sampling error only, for a simple random sample at a 50% share; the AI's own labelling error is measured separately against the gold set ([Evaluation plan](07-evaluation-plan.md)).

```latex
\text{Margin of error} = 1.96 \sqrt{\frac{p(1 - p)}{n}}, \quad p = 0.5
```

## Why a manual team would not be more accurate

- **Humans disagree with each other.** Three trusted crowd workers gave the same sentiment label to only 69% to 73% of tweets, with Fleiss' kappa of 0.22 to 0.32 ([arXiv 1801.05802](https://arxiv.org/pdf/1801.05802)). Agreement between English annotators in a study of 1.6 million human-labelled tweets was a Krippendorff's alpha of 0.613 ([Mozetič et al.](https://pmc.ncbi.nlm.nih.gov/articles/PMC4858191)). A manual team is not ground truth; it is 49 judges applying the definitions 49 slightly different ways.
- **One model applies one definition.** The classifier uses one versioned prompt and one set of examples for every mention, and is held to the human ceiling on the gold set ([Evaluation plan](07-evaluation-plan.md)).
- **Fatigue and drift.** Human labels drift over a long week; a fixed model version does not tire, and the weekly drift check catches any shift.
- **Evidence from a like-for-like test.** On 12,000 public-health tweets scored against expert labels, GPT-4 Turbo reached 71.5% accuracy and Mechanical Turk workers 70.2%; the model took about an hour and US$6, the crowd one week to 10 days and US$120 to US$200 ([arXiv 2502.06150](https://arxiv.org/pdf/2502.06150)).
- **Time.** A manual team finishes a week's labelling at the end of that week; PSI labels each day's mentions within 24 hours, so report day starts with the week already labelled.

People stay in the loop where judgement matters: the editor, the gold-set annotators and the weekly drift check. The system moves people from counting comments to judging the result.

## How cost is tracked

- **Per run.** Every model call is logged with its `run_id`, model version and token counts, so each run's token spend is known and compared with this page's figures ([SLOs and observability](12-slos-and-observability.md)).
- **Per month.** A Google Cloud billing budget alert fires at the US$1,000 infrastructure allowance.
- **After Phase 1.** The planning assumptions (volume, pre-filter share, tokens per mention) are replaced by measured values and this page is recomputed.

## Related documents

- [ADR 0003: Claude models on Vertex AI, tiered by job](adr/0003-claude-on-vertex-tiered-by-job.md)
- [ADR 0005: RAG never counts](adr/0005-rag-never-counts.md)
- [ADR 0008: Batch labelling, 50 mentions per request](adr/0008-batch-labelling-50-per-request.md)
- [PRD](01-prd.md)
- [System design](02-system-design.md)
- [RAG and context](06-rag-and-context.md)
- [Evaluation plan](07-evaluation-plan.md)
- [Deployment strategy](10-deployment-strategy.md)
- [SLOs and observability](12-slos-and-observability.md)
- [Risk register](risk-register.md)

## Sources

- [Claude pricing](https://platform.claude.com/docs/en/about-claude/pricing)
- [USD to MYR, Wise](https://wise.com/us/currency-converter/usd-to-myr-rate)
- [Measuring news media sympathy on Twitter after crisis events, arXiv 1801.05802](https://arxiv.org/pdf/1801.05802)
- [Mozetič et al., Multilingual Twitter Sentiment Classification: The Role of Human Annotators, PLoS ONE 2016](https://pmc.ncbi.nlm.nih.gov/articles/PMC4858191)
- [Zero-shot LLM labelling versus crowdsourcing for public-health tweets, arXiv 2502.06150](https://arxiv.org/pdf/2502.06150)
- [Data analyst salary in Malaysia 2026, AITraining2U](https://www.aitraining2u.com/blog/data-analyst-salary-malaysia-2026.html)
