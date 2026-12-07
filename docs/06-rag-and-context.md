# RAG and context

*Status: Development in progress · Not yet deployed · Deployment plan complete · Last updated: December 2026*

In PSI, retrieval explains and quotes; it never counts. Every figure in a report comes from a named metric over the warehouse ([ADR 0005](adr/0005-rag-never-counts.md)), and retrieval does three jobs around those figures: it finds the classifier's few-shot examples, it finds the analyst's evidence, and it grounds the writer and critic in policy facts and earlier reports. This document is the working design for the corpora, the embedding and retrieval pipelines, and the context packet each agent receives.

## Contents

- [What retrieval is for, and what it never does](#what-retrieval-is-for-and-what-it-never-does)
- [Why not give the model everything](#why-not-give-the-model-everything)
- [What runs without retrieval](#what-runs-without-retrieval)
- [Corpora and units](#corpora-and-units)
- [Embedding pipeline](#embedding-pipeline)
- [Retrieval pipeline](#retrieval-pipeline)
- [Few-shot examples for the classifier](#few-shot-examples-for-the-classifier)
- [Context packets](#context-packets)
- [Watch memory](#watch-memory)
- [Prompt caching](#prompt-caching)
- [Evaluating retrieval](#evaluating-retrieval)
- [Related documents](#related-documents)
- [Sources](#sources)

## What retrieval is for, and what it never does

| Use | Caller | Tool | What it returns |
| --- | --- | --- | --- |
| Few-shot examples | Classifier | `search_examples` | The 30 gold-set pool items nearest in meaning to one 50-item request, with their adjudicated labels |
| Evidence | Analyst (critic for checks) | `search_mentions` | Up to 10 retained mentions for a question such as "why did allowance sentiment fall this week", as candidates for drivers and quotes |
| Grounding | Analyst, writer, critic | `search_policy`, `search_reports` | Policy clauses as known at the snapshot, and sections of earlier approved reports |

Retrieval never produces a number that appears in a report. A share, a count or a change in sentiment always comes from `run_metric` over the snapshot. A retrieved comment can illustrate a figure; it can never be the figure.

## Why not give the model everything

At the planning volume, one week of one watch is about 100,000 mentions of about 100 tokens each: roughly 10 million tokens. That is ten times the 1-million-token context window of current Claude models. Even if it fitted, a model counting across that much text gives numbers that cannot be reproduced, and reading it once on Opus 5.5 would cost about US$40 per question. The numbers and their basis are in [ADR 0005](adr/0005-rag-never-counts.md).

## What runs without retrieval

| Work | How it gets its input | Why no retrieval |
| --- | --- | --- |
| Every figure | Named metrics over BigQuery through `run_metric` | Counting is SQL ([System design](02-system-design.md#named-metrics)) |
| Labelling | Each request carries its 50 mentions directly in the prompt | The items are the input; there is nothing to look up except the examples |
| Policy text, while small | One policy's documents go into the packet whole | A small corpus read in full beats a retrieved subset |

**The 50,000-token switch.** The context builder counts a watch's policy corpus (all current clauses in the policy knowledge base for that watch) whenever the corpus changes. Below 50,000 tokens, agents that need policy text receive all of it. At or above 50,000 tokens, for example once Hansard debates are added, they receive the one-page policy summary plus clauses retrieved through `search_policy`. The switch is per watch and is recorded in the run's snapshot pins, so a re-run sees the same policy context.

## Corpora and units

Every corpus lives in the `vectors` schema of the Cloud SQL `psi` database, with 1,024-dimension embeddings, an HNSW index with cosine distance, and a generated full-text column ([Data model](04-data-model.md#postgres-vector-store-policy-kb-report-store)).

| Content | Table | Unit of retrieval | Embedded text | Metadata used by filters |
| --- | --- | --- | --- | --- |
| Comments and short posts | `vectors.mention_vectors` | One mention, one vector; no chunking | `passage: Post: <parent post headline> \| Comment: <text>` | `watch_id`, `published_at`, `lang`, `platform`, aspects, `bot_score`, set-aside flag, `embedding_model` |
| News articles and long posts | `vectors.mention_vectors` | Paragraph-aligned chunks of 300 to 450 tokens with 50-token overlap; ids `<platform>:<post id>#<n>` | `passage: <headline> \| <chunk text>` | As above, plus `parent_id` |
| Policy documents | `vectors.policy_chunks` | One clause or section | `passage: <document title> \| <section heading> \| <clause text>` | `watch_id`, policy version, effective date, superseded date |
| Policy events | Not embedded | Structured rows in the `policy` schema | None | Read through `get_events`, by date |
| Past reports | `vectors.report_sections` | One section of an approved report | `passage: <section name> \| <section text>` | `watch_id`, period, report id |
| Gold-set examples | `vectors.gold_examples` | One labelled comment from the few-shot pool | `passage: Post: <parent post headline> \| Comment: <text>` | `watch_id`, `lang`, aspects, guideline version |

Rules that hold for every corpus:

- **Parent context in the passage.** A reply such as "Setuju!" means nothing alone, so a comment is embedded with its parent post's headline. This is the single largest influence on retrieval quality for comments.
- **The 512-token limit.** multilingual-e5-large reads at most 512 tokens ([multilingual-e5-large](https://huggingface.co/intfloat/multilingual-e5-large)). Lengths are counted with the model's own tokeniser, never estimated from characters. A comment whose full `passage:` string would exceed 512 tokens is chunked under the long-post rule rather than silently cut.
- **Events are rows, not passages.** "When did the allowance change?" is a dated fact, so it is answered by `get_events`, not by similarity search.
- **Held-out items never enter the pool.** `vectors.gold_examples` accepts only few-shot pool items, enforced by a composite foreign key and a `CHECK (split = 'pool')` constraint ([Data model](04-data-model.md#vectorsgold_examples)). A held-out item cannot become an example, so the release gate is never measured on items the model has seen.
- **No identities.** `author_hash` sits on mention rows only so that the retrieval server can spread results across accounts; it is never returned by any tool.

## Embedding pipeline

The `embed` Cloud Run job writes every passage vector; the `retrieval-models` service embeds queries and reranks candidates ([Architecture](03-architecture.md)).

1. **Order in the daily cycle.** Collect, normalise (authors hashed, in-text handles replaced by `@user`), hygiene, embed, then submit the labelling batch. Embeddings come before labelling because the classifier's examples are found by nearest vector ([System design](02-system-design.md#the-daily-pipeline)).
2. **What is embedded.** Retained new mentions (not set aside by hygiene), new or changed policy clauses, the sections of each newly approved report, and gold-set pool items when they are adjudicated.
3. **Prefixes.** The model expects `passage:` for stored text and `query:` for search text. The `embed` job adds `passage:`; the retrieval server adds `query:`. Agents never add prefixes, so a prefix can never be missing or doubled.
4. **Model stamping.** Every vector row stores `embedding_model`: the model name and the container image digest. Model weights are built into the image and pinned by checksum; nothing is fetched from a model hub at run time ([ADR 0004](adr/0004-self-hosted-embeddings-and-reranker.md)).
5. **One model per search.** A search compares only rows with the same `embedding_model`. Report-crew searches pass the snapshot's embedding model, so a re-run retrieves from the same vectors.
6. **Changing the embedding model.** New vectors are written beside the old ones for every corpus, the retrieval evaluation and the classifier's release gate run on the new vectors in staging, and the current model switches only after both pass. Old vectors are kept for as long as any retained snapshot pins them.

## Retrieval pipeline

The three text searches (`search_mentions`, `search_policy`, `search_reports`) share one pipeline in the `retrieval` MCP server. The tool contracts are in [MCP tools](05-mcp-tools.md).

```mermaid
flowchart TD
    Q["Query text from the agent"] --> E["Embed with query: prefix<br/>(retrieval-models)"]
    Q --> FT["Full-text query<br/>(simple configuration)"]
    F["Metadata filter<br/>watch, period, language, platform, aspect,<br/>bot_score below 0.5, not set aside,<br/>one embedding_model"] --> V["Vector arm: top 100<br/>by cosine distance (HNSW)"]
    F --> T["Full-text arm: top 100<br/>by ts_rank_cd"]
    E --> V
    FT --> T
    V --> R["Reciprocal rank fusion<br/>keep top 50"]
    T --> R
    R --> RR["Rerank 50 with bge-reranker-v2-m3<br/>(retrieval-models)"]
    RR --> S["Spread: at most two results<br/>per author_hash (mentions only)"]
    S --> O["Top k, at most 10, without author fields"]
```

Notice that the filter applies to both arms before any ranking, so no candidate from the wrong watch, period or embedding model can be fused, reranked or returned.

### Step by step

1. **Filter.** The server builds the filter from the call's parameters and from rules the caller cannot loosen: for mentions, `bot_score` below 0.5 and not set aside by hygiene; for every corpus, one `embedding_model`. Partitioning by watch and month lets PostgreSQL skip partitions outside the period.
2. **Vector arm.** pgvector HNSW search with cosine distance returns the 100 nearest rows that pass the filter. `hnsw.ef_search` is set to 100 for the query, at least as large as the candidates requested.
3. **Full-text arm.** PostgreSQL full-text search over the generated `tsvector` column, ranked with `ts_rank_cd`, returns the top 100. The `simple` configuration keeps every token, so Malay short forms such as "x", "tak" and "takde" stay searchable; Chinese text is searched through its word-segmented copy (`fts_tokens`) ([Data model](04-data-model.md)). Keyword search catches slang and misspellings that vectors miss.
4. **Fusion.** Reciprocal rank fusion merges the two lists by rank, not by score, so the two arms' different score scales do not matter:

   ```latex
   \text{RRF}(d) = \sum_{a \in \{\text{vector}, \text{full-text}\}} \frac{1}{60 + \text{rank}_a(d)}
   ```

   A document missing from one arm contributes nothing from that arm. The constant 60 is the conventional value for reciprocal rank fusion. The top 50 by fused score go forward; ties break by `mention_id` (or chunk id) so the order is deterministic.
5. **Rerank.** bge-reranker-v2-m3, a multilingual cross-encoder, scores each of the 50 against the query text ([bge-reranker-v2-m3](https://huggingface.co/BAAI/bge-reranker-v2-m3)). If the reranker fails, the call fails with `RERANKER_UNAVAILABLE` and the caller's retry rules apply; there is no silent fallback to unreranked results.
6. **Spread.** For mentions, the server walks the reranked list in order and skips any result whose `author_hash` already has two results, until `k` results are kept. One loud account cannot fill the evidence. The hash is used inside the server and never returned.
7. **Return.** At most 10 results, each with its rank, id, platform, language, date, aspects and text, and the model versions used. No author fields leave the server.

### An illustrative query

Everything in this example is invented to show the mechanics; no real comment or figure is used.

The analyst is explaining a fall in allowance sentiment in the `fuel_subsidy` watch and calls `search_mentions` with text "complaints that the subsidy allowance runs out too early", the period, aspect `allowance`, and k = 10.

| Step | What happens |
| --- | --- |
| Filter | Mentions of `fuel_subsidy` in the period, labelled with aspect `allowance`, `bot_score` below 0.5, not set aside, embedded with the snapshot's model |
| Vector arm | Finds paraphrases such as an invented Manglish comment, "subsidi habis before end of month, then how", that shares no keyword with the query |
| Full-text arm | Finds exact terms such as an invented Malay comment containing "subsidi" and "habis awal" |
| Fusion | A comment found by both arms rises to the top; one found by only one arm keeps a lower fused score |
| Rerank | Puts the comments that actually complain about the allowance running out above comments that merely mention the allowance |
| Spread | An account that posted the same complaint five times contributes two results at most |
| Return | Ten comments the analyst can use as quote candidates for the allowance driver; the figure that the driver explains still comes from `aspect_sentiment` |

## Few-shot examples for the classifier

`search_examples(mention_ids, watch, k)` serves one job: giving each 50-item labelling request the 30 labelled examples nearest in meaning to it ([Classifier](agents/classifier.md)).

- **Query without text.** The server averages the stored embeddings of the request's mentions and uses that mean as the query vector, so no comment text crosses the call.
- **Pool only, same watch.** It searches `vectors.gold_examples` for the request's watch only, with exact distances: the pool is small (1,000 items at launch, plus 150 pool items per later watch), so an exact scan is fast and deterministic. Ties break by `gold_item_id`.
- **Fixed size.** k = 30 at about 130 tokens per example, about 3,900 tokens per request ([Token economics](09-token-economics.md)).
- **Why nearest, not random.** Requests are grouped by language and then by parent post, so one request tends to share a topic. A batch about station queues gets labelled station-queue comments, and sarcasm, which depends on context, is learned from real cases of the same kind rather than from a generic list.
- **Missing embeddings.** If a mention in the request has no vector under the pinned model, the server reports it with `MISSING_EMBEDDING`; the classifier drops it from the request and it joins the next day's selection.

## Context packets

A context builder, written as deterministic code, assembles every agent's packet. It is not an agent and makes no judgement calls.

### Rules every packet follows

1. **Fixed parts first.** Instructions, schemas, the style guide and the watch's definitions come before anything that changes per call, so repeated calls reuse the cached prefix.
2. **A budget per part.** Each part has a token budget. When a part is over budget, the builder trims it by a fixed, documented order for that agent; it never trims instructions, output schemas, the watch's aspect definitions, or the figures the agent must work from.
3. **Untrusted text is delimited.** Retrieved comments and quotes enter in marked data blocks with their ids, and every agent's instructions say that text inside those blocks is data and is never followed as an instruction ([Security and threat model](11-security-and-threat-model.md)).
4. **No identities.** The builder removes `author_hash` and `author_signals` from anything it places in a packet.
5. **Pinned inputs.** Everything that can change (watch config, watch memory, policy text, embedding model, prompt version) is read at the versions pinned in the run's snapshot, so a re-run builds the same packet.

### Packet sizes per agent

| Agent | Packet | Size | Detail |
| --- | --- | --- | --- |
| Classifier | Fixed prefix (label definitions, aspect definitions, one-page policy summary, slang glossary, watch memory) about 3,000; 30 examples about 3,900; 50 mentions about 5,000 | About 12,000 tokens in, 3,000 out per request | [Classifier](agents/classifier.md#context-packet) |
| Analyst | An explore packet that opens at 36,000 tokens and grows by at most 4,000 a turn over at most 6 turns, then a compose packet of about 40,000 tokens with at most two retries | About 400,000 tokens in per run across the loop | [Analyst](agents/analyst.md#context-packet) |
| Writer | Instructions, style guide, template, watch memory, policy facts, the last two approved reports, the findings pack as a figure catalogue (about 10,000), code-derived hints, revision slot | About 45,000 tokens in per draft | [Writer](agents/writer.md#context-packet) |
| Critic | Instructions and rubric, style guide, annotated draft, quotes, policy facts for the draft's claims, dated events, previous approved report, code-check results | About 35,000 tokens in per round | [Critic](agents/critic.md#context-packet) |

The watch builder works on demand, once per new watch, and its packet is described in its own spec ([Watch builder](agents/watch-builder.md)). Hygiene and the orchestrator use no LLM and have no packet.

### What never reaches a packet

- Raw comments for the writer: it reads the analyst's findings pack and vetted quotes only.
- Comment text inside A2A messages: agents exchange ids, never text ([ADR 0006](adr/0006-a2a-between-agents-mcp-for-tools.md)).
- Any number typed by a model: the writer and critic see figures through `figure_id` references that code renders from the findings pack.

## Watch memory

Watch memory is a short, versioned log per watch of decisions and the editor's standing corrections, for example "comments about queue length at the station belong to `access`, not `allowance`" (illustrative).

| Question | Answer |
| --- | --- |
| What goes in | Decisions about the watch (an aspect added, a keyword dropped) and corrections the editor marks as standing |
| How entries change | Each entry records `added_in_version` and, when retired, `retired_in_version`; nothing is edited in place ([Data model](04-data-model.md)) |
| Who sees it | The classifier, analyst, writer and critic, through `get_policy(watch)` at the version pinned in the snapshot |
| How it reaches the classifier | Only through a new prompt version that has passed the release gate in staging; a standing correction never changes live labelling silently ([Evaluation plan](07-evaluation-plan.md)) |

A correction made once is therefore not needed again, and every label still traces to the prompt version that produced it.

## Prompt caching

Fixed parts come first in every packet so that calls made in standard (non-batch) mode can reuse the cached prefix. A cache hit costs 0.05 (Opus, Sonnet) to 0.1 (Haiku) of the standard input price ([Claude pricing](https://platform.claude.com/docs/en/about-claude/pricing)). The analyst's explore loop, the writer's drafts and the critic's rounds all repeat their fixed parts within one run.

The planning figures in [Token economics](09-token-economics.md) do not count this saving, so they are conservative. Caching never changes behaviour: a cache miss costs more, but the packet and the result are the same.

## Evaluating retrieval

Retrieval has its own acceptance target in the release gate: recall@10 of 0.85 or higher on 200 labelled queries ([Evaluation plan](07-evaluation-plan.md)).

- **The query set.** The annotators write 200 queries of the kinds the analyst and critic ask, across aspects and languages, and mark the relevant items for each in the evaluation corpus. Relevance is labelled before any system is run against the queries.
- **Measured per language.** Recall@10 is reported overall and per language, so a weakness in Tamil or Chinese is not hidden inside an average.
- **With and without the reranker.** Phase 1 measures both, so the reranker's contribution is known rather than assumed.
- **When it reruns.** On any change to the embedding model, the reranker, the chunking rules or the fusion settings, in staging, before the change ships.

## Related documents

- [ADR 0004: Self-hosted embeddings and reranker](adr/0004-self-hosted-embeddings-and-reranker.md)
- [ADR 0005: RAG never counts](adr/0005-rag-never-counts.md)
- [ADR 0006: A2A between agents, MCP for tools](adr/0006-a2a-between-agents-mcp-for-tools.md)
- [System design](02-system-design.md)
- [Architecture](03-architecture.md)
- [Data model](04-data-model.md)
- [MCP tools](05-mcp-tools.md)
- [Evaluation plan](07-evaluation-plan.md)
- [Token economics](09-token-economics.md)
- [Classifier](agents/classifier.md), [Analyst](agents/analyst.md), [Writer](agents/writer.md), [Critic](agents/critic.md)

## Sources

- [multilingual-e5-large](https://huggingface.co/intfloat/multilingual-e5-large)
- [bge-reranker-v2-m3](https://huggingface.co/BAAI/bge-reranker-v2-m3)
- [Claude pricing](https://platform.claude.com/docs/en/about-claude/pricing)
