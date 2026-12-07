# ADR 0005: RAG never counts

*Status: Development in progress · Not yet deployed · Deployment plan complete · Last updated: December 2026*

**Decision status:** Accepted, December 2026

Every figure in a PSI report comes from a named SQL metric, run by `run_metric` over BigQuery against the run's frozen snapshot. Retrieval supplies few-shot examples, evidence and grounding; it never produces a number. One watch-week at planning volume is about 10M tokens, ten times the context window of current Claude models, and a count made by a model reading text cannot be reproduced.

## Context

A PSI report is numbers first: net sentiment overall and by aspect, platform and language, change from the previous period, spikes and a 95% bootstrap range. The PRD requires every figure to come from a named metric ([FR-12](../01-prd.md#fr-12-compute-every-figure-with-named-metrics)), to be checked before the editor sees it ([FR-14](../01-prd.md#fr-14-machine-check-every-draft-critic-phase-2)) and to recompute later with the same result ([FR-16](../01-prd.md#fr-16-trace-every-figure-to-its-snapshot), [NFR-3](../01-prd.md#nfr-3-traceability-and-reproducibility)).

Five facts rule out letting a model count.

1. **Size.** 100,000 mentions × ~100 tokens ≈ 10M tokens per watch-week: 10× the 1M-token context window of current Claude models.
2. **Reproducibility.** A model counting across text can answer differently on each read, and nobody can recompute its answer later.
3. **Cost.** One read of a watch-week on Opus 5.5 costs about US$40, for each question asked. The whole report crew is planned at US$3.89 a week.
4. **Untrusted input.** Comments can carry instructions aimed at a model ([R-20](../risk-register.md#security)). A number a model derives from text can be steered by that text.
5. **Retrieval is a biased sample by design.** It drops likely bots, keeps two results per `author_hash` and a top 10, over an approximate HNSW index. That picks good evidence and makes any count over retrieved items meaningless.

## Decision

1. **Figures.** Every figure is the result of `run_metric(name, params)` on the warehouse MCP server. A named metric is a reviewed, tested, versioned SQL query over the snapshot's table versions (for the range, spike and cluster metrics, SQL followed by fixed, seeded post-processing in code); parameters (watch, period, aspect, platform, language) select the cut. Net sentiment uses the weighted formula and is always reported beside the unweighted figure.
2. **Provenance.** Each figure in the findings pack carries its metric name, metric version, parameters and `snapshot_id`. A figure without them fails schema validation.
3. **No other path makes a number.** No tool runs raw SQL. Agents never compute figures in a prompt, from retrieved items or in generated code. "Seven of the ten retrieved comments were negative" is never a figure in a report.
4. **What runs without RAG.** Numbers (SQL over BigQuery). Labelling (each batch of 50 mentions goes straight into the prompt). Policy text, while the watch's policy corpus is under 50,000 tokens: it goes in whole.
5. **What uses RAG.** Three jobs only: (1) classifier few-shot, the 30 nearest gold-set examples per batch; (2) analyst evidence, for example the comments behind a fall in `allowance` sentiment that a metric has already shown; (3) writer and critic grounding, meaning policy facts and the previous report.
6. **Checks.** The critic recomputes every figure with the same metric and parameters, and finds every quote by `mention_id`. In Phase 1, before the critic exists, the same checks run by hand.

```mermaid
flowchart LR
  BQ["BigQuery snapshot"] --> RM["run_metric (named SQL)"]
  VS["Vector store and full-text index"] --> RT["retrieval tools"]
  RM -- figures --> AN["Analyst"]
  RT -- evidence and quotes --> AN
  AN --> FP["Findings pack"]
  FP --> WR["Writer"]
  WR --> CR["Critic"]
  CR -- recompute --> RM
  CR -- find quote by mention id --> BQ
```

Notice that figures enter the findings pack only through `run_metric`, and the critic checks them by calling the same tool, not by reading the draft's text.

## Alternatives considered

| Alternative | What it offers | Why rejected |
| --- | --- | --- |
| Long-context analysis: give the model the whole week | Reads nuance in every comment; no metric catalogue | A watch-week is 10× the context window, so the text must be split and summarised, and counts built from summaries cannot be recomputed. About US$40 per read per question on Opus 5.5. Every comment in the read can try to steer the answer. |
| LLM-estimated percentages from a sample | Cheap and quick; no labelling of every mention | Sampling error alone at 2,000 mentions a week is ±2.2 points overall and ±24.0 points for one aspect × language × platform cell, before the model's own estimation error. The estimate does not reproduce. PSI already labels every mention, at US$2.37 a week at planning volume. |
| Vector-store-only analytics: count by similarity search | One store; questions asked in plain language | A count from similarity search depends on k, a similarity threshold, the approximate index and the embedding model version. Change any of them and the number moves. Labels and engagement live in BigQuery, the single source of truth for numbers. |
| Let the analyst write ad hoc SQL | Most flexible: a new question is answered the same morning | Untested SQL can be wrong while looking right. Classifications hold one row per mention per model version, so a query that forgets to pick one version double-counts. The critic would have to audit SQL, not recompute a known metric, and the analyst would need wider BigQuery access. With named metrics an agent cannot invent a number. |

## Consequences

Positive:

- Every figure is reproducible from its `snapshot_id`, metric version and parameters, so the critic's number check is mechanical: 100% match or the draft fails.
- Report-crew cost does not grow with volume. The analyst costs US$2.42 a run and the whole crew US$3.89 a week at any volume, because it reads metric outputs and a findings pack of about 10,000 tokens, never the week's comments.
- Injected text cannot change a number: labels are schema-validated short codes, and the arithmetic is SQL ([R-20](../risk-register.md#security)).
- A model stating a figure that is not in the data is a low risk, with exposure 5 ([R-19](../risk-register.md#model-quality)).

Negative:

- **The metric catalogue is code to maintain.** Each metric needs its SQL, a fixture test with hand-computed expected values, a version and a description, and changes go through review and staging.
- **A new question needs a new named metric.** If the editor asks for a cut no metric covers, the analyst records it as an open question in the findings pack and the figure arrives in a later run. Parameters on existing metrics answer most cuts, but not all.
- **Old snapshots need old metric versions,** so versions are kept, never overwritten.
- **Evidence is illustrative, not representative.** Retrieved comments show what people said; they are not a sample of how many said it. The writer's template and the critic hold that line.
- **The 50,000-token switch.** Below it the whole policy text is in context; above it retrieval chooses clauses and can miss one. The critic's check of every claim against the policy KB covers that gap.

## How we will know it is working

| Check | Target or signal | Where it is tracked |
| --- | --- | --- |
| Numbers match recomputation from the snapshot | 100% of numbers in every draft (hard fail) | [Evaluation plan](../07-evaluation-plan.md), release gate |
| Quotes found by `mention_id` | 100% of quotes in every draft (hard fail) | [Evaluation plan](../07-evaluation-plan.md) |
| Provenance on every figure | No findings pack passes schema validation with a figure lacking metric name, version, parameters or `snapshot_id` | [Analyst](../agents/analyst.md) |
| Unsupported claims | Critic flags on analyst claims with no metric behind them ([R-20](../risk-register.md#security) early-warning signal); critic failure rate per draft ([R-19](../risk-register.md#model-quality)) | [Critic](../agents/critic.md) |
| Metric tests | Every named metric passes its fixture test before release | [MCP tools](../05-mcp-tools.md) |
| Evidence quality | Retrieval recall@10 of 0.85 or higher on 200 labelled queries | [Evaluation plan](../07-evaluation-plan.md) |

## Related documents

- [PRD](../01-prd.md): FR-12, FR-14, FR-16, NFR-3
- [RAG and context](../06-rag-and-context.md)
- [MCP tools](../05-mcp-tools.md)
- [Data model](../04-data-model.md)
- [Token economics](../09-token-economics.md)
- [Analyst](../agents/analyst.md), [Writer](../agents/writer.md), [Critic](../agents/critic.md)
- [Risk register](../risk-register.md)
- [ADR 0004](0004-self-hosted-embeddings-and-reranker.md), [ADR 0006](0006-a2a-between-agents-mcp-for-tools.md), [ADR 0008](0008-batch-labelling-50-per-request.md)

## Sources

- [Claude pricing](https://platform.claude.com/docs/en/about-claude/pricing)
