# System design: Policy Sentiment Intelligence

*Status: Development in progress · Not yet deployed · Deployment plan complete · Last updated: December 2026*

PSI does most of its work every day: it collects each watch's new mentions, sets noise aside in code, embeds what remains and labels it in one batch job, so report day only freezes a snapshot, computes figures and drafts. On report day the run opens at 07:00 MYT and a machine-checked weekly draft reaches the editor by 10:00 MYT. Every figure comes from a named metric over that frozen snapshot; models label, explain and write, but never count. Pictures of structure live in [Architecture](03-architecture.md) and schemas in [Data model](04-data-model.md); behaviour, logic and failure handling live here.

## Contents

- [Design principles](#design-principles)
- [Components by layer](#components-by-layer)
- [The daily pipeline](#the-daily-pipeline)
- [The report-day run](#the-report-day-run)
- [Named metrics](#named-metrics)
- [Watch lifecycle](#watch-lifecycle)
- [Models per job](#models-per-job)
- [Failure handling and recovery](#failure-handling-and-recovery)
- [Capacity and scaling](#capacity-and-scaling)
- [Security and privacy in the design](#security-and-privacy-in-the-design)
- [Cost summary](#cost-summary)
- [Related documents](#related-documents)
- [Sources](#sources)

## Design principles

Seven principles decide every behaviour below, and each rests on a recorded decision.

| Principle | What it means in behaviour | Rests on |
| --- | --- | --- |
| Licensed data only | Collectors read only the sources in the PRD's source table, through the Meltwater API and official platform APIs. There is no scraper and no fallback to one when a source fails: a missing source is a stated gap. | [ADR 0001](adr/0001-licensed-and-official-data-only.md) |
| Aggregate only | Author identifiers become `author_hash` before anything is written. Tools return `author_hash` only, retrieval keeps at most two results per `author_hash`, and no code path answers "who said this". | [ADR 0009](adr/0009-aggregate-only-reporting.md) |
| Numbers in code; RAG never counts | Every figure is the output of a named metric run by `run_metric` over BigQuery. Retrieval finds evidence and quotes; an LLM never produces a number that reaches a report. | [ADR 0005](adr/0005-rag-never-counts.md) |
| Cheapest model that passes the gate | Each job uses the least costly model that meets the release gate for that job: Haiku 5.5 labels in batch, Sonnet 5.5 critiques, Opus 5.5 analyses and writes. Labelling goes 50 mentions per request through Vertex AI Batch. | [ADR 0003](adr/0003-claude-on-vertex-tiered-by-job.md), [ADR 0008](adr/0008-batch-labelling-50-per-request.md) |
| Deterministic where possible | Workflow control, retries, bot scoring, completeness checks and every countable check run as code. LLMs do only what needs language judgement. | [ADR 0007](adr/0007-deterministic-orchestrator-and-hygiene.md) |
| Human sign-off | The editor approves every watch and every report. The orchestrator escalates to the editor; it never releases, and no model output reaches the client without approval. | PRD constraint ([FR-15](01-prd.md#fr-15-approve-edit-or-send-back-every-report)); kept out of model control by [ADR 0007](adr/0007-deterministic-orchestrator-and-hygiene.md) |
| Traceability by snapshot | A run reads only its frozen snapshot. Every figure carries its metric name, parameters and `snapshot_id`; every label carries `model_version` and `prompt_version`. | [ADR 0005](adr/0005-rag-never-counts.md); [FR-16](01-prd.md#fr-16-trace-every-figure-to-its-snapshot) |

The agent and tool boundaries that make these principles enforceable (A2A between agents, MCP for every data access) rest on [ADR 0006](adr/0006-a2a-between-agents-mcp-for-tools.md). Region and model hosting rest on [ADR 0002](adr/0002-google-cloud-asia-southeast1-via-mygovcloud.md) and [ADR 0004](adr/0004-self-hosted-embeddings-and-reranker.md).

## Components by layer

PSI has four layers, and each talks only to the next. The table gives each layer's behavioural role; diagrams of containers, deployment and interfaces are in [Architecture](03-architecture.md).

| Layer | Components | Role in behaviour |
| --- | --- | --- |
| Data | Collectors (Cloud Run jobs, plain code), normaliser, embedding job | Pull each source on its cadence, hash author identifiers, land payloads, map them to mentions, compute embeddings. No judgement, no LLM. |
| Context | Raw bucket, warehouse (BigQuery), vector store (Cloud SQL for PostgreSQL with pgvector), policy KB, report store | Hold every payload, mention, label, embedding, policy fact, draft and snapshot. The warehouse is the single source of truth for numbers. |
| Tool (MCP) | Meltwater MCP (bought); `warehouse`, `retrieval`, `policy-kb`, `reports` (built) | The only way an agent touches data. Named metrics instead of SQL, `author_hash` instead of handles, every call logged with `run_id`. Tool contracts: [MCP tools](05-mcp-tools.md). |
| Agent (A2A) | Orchestrator, watch builder, hygiene, classifier, analyst, writer, critic; the editor (a person) | Orchestrator and hygiene are code. The five LLM agents each do one job, return schema-validated output and hand results back as references. Specs: [Agents](agents/README.md). |

Two rhythms run over these layers. The **daily pipeline** (collection, hygiene, embeddings, labelling) runs for every active watch every day. The **report-day run** (snapshot, metrics, report crew, editor) runs once per watch per report day. Cloud Scheduler starts both; each is a Cloud Workflows workflow that calls the orchestrator service step by step, so a crash resumes at the step that failed rather than starting again.

## The daily pipeline

The daily pipeline turns one day of raw payloads into labelled, embedded mentions, so report day starts with the period already labelled. It runs once per active watch per day, under a daily execution id derived from `watch_id` and the MYT date. That id travels in the `run_id` field of every task and tool call, so daily work is logged and traced exactly like a report run.

```mermaid
flowchart TD
    S["Cloud Scheduler 00:30 MYT"] --> C["Collectors: Meltwater export, YouTube, X"]
    O["Owned-account pulls every 6 hours"] --> HA
    C --> HA["Replace author ids with author_hash"]
    HA --> R["Raw bucket, write-once"]
    R --> N["Normalise to mentions, dedupe"]
    N --> CUT{"All daily sources landed, or 04:00 MYT?"}
    CUT -- "not yet" --> WAIT["Wait and poll"]
    WAIT --> CUT
    CUT -- "yes" --> HY["Hygiene daily pass"]
    HY --> SA{"Set aside?"}
    SA -- "duplicate, likely bot, off-topic" --> KEEP["Kept with reason, never labelled"]
    SA -- "retained" --> EM["Embed retained mentions"]
    EM --> GR["Requests of 50, each with 30 nearest examples"]
    GR --> BJ["One Vertex AI batch job"]
    BJ --> VAL{"Request output valid?"}
    VAL -- "yes" --> WR["Write whole request"]
    VAL -- "no" --> RT["Retry, split, catch-up, then flag"]
```

Notice that nothing reaches a model until hygiene has run, and that a request's labels are written whole or not at all.

### Collection per source

Collectors are plain code on fixed schedules. Each pull writes a new object to the raw bucket; nothing is overwritten.

| Source | Cadence | When it runs | What a pull covers |
| --- | --- | --- | --- |
| Meltwater Listening | Daily | 00:30 MYT, for the MYT day just closed | The recurring export for the watch's one saved search. Export, not search, because Meltwater recommends export for large pulls ([Meltwater listening overview](https://developer.meltwater.com/guides/listening/overview)). |
| Client owned accounts | Every 6 hours | 00:00, 06:00, 12:00 and 18:00 MYT | Every post carrying the watch's `owned_posts` tag that falls in the open reporting period: all comments, reactions, the reaction breakdown and post insights. Re-reading the whole period picks up late comments and updated counts. |
| YouTube public | Daily | 00:30 MYT | Comments on news channels' videos about the policy. |
| X | Daily | 00:30 MYT | Extra depth where Meltwater's X coverage is thin. |
| Policy facts | On change | Checked daily; written only when content changes | Official texts and dated events into the policy KB, each with its source reference. |
| Meltwater streaming (Phase 3) | Real time | Webhook into the ingest service | Used only for spike alerts to editors; kept apart from the mention table, so report figures come from daily collection only ([FR-20](01-prd.md#fr-20-alert-editors-to-spikes-phase-3)). |

The 00:30 MYT start is a planning time; Phase 0 sets it from the export's real delivery time.

### Author identifiers hashed at ingest

Collectors replace every author identifier (handle, display name, profile URL, user id) with `author_hash`, and every `@handle` token inside post or comment text with `@user`, before a payload is written. Everything else in the payload lands unchanged.

- The hash is a keyed hash (HMAC-SHA-256) of the platform name and the platform's stable user id, so a renamed account keeps one hash.
- The key is the salt held in Secret Manager, readable only by the ingest service accounts. There is one salt per environment. Changing it would split one account's history and weaken bot scoring, so a change is a planned migration, not a routine rotation ([ADR 0009](adr/0009-aggregate-only-reporting.md)).
- If the salt cannot be read, the collector writes nothing and fails. PSI never writes an unhashed identifier as a fallback.
- Records with no author (most news articles) carry no `author_hash`.

No handle or display name is stored anywhere in PSI, including the raw bucket. `author_signals` (account age, follower bucket, posting rate) are derived at ingest and used only for bot scoring.

### Normalisation and dedupe

The normaliser maps each raw payload to the mention schema ([Data model](04-data-model.md)) and links every mention back to the payload it came from.

- `published_at` is converted to MYT (UTC+8). Period membership is always decided on `published_at`, never on collection time.
- `lang` comes from the source's language field where present, otherwise from a language identifier run in code. A code-switched comment takes its dominant language; Manglish is `en`.
- News articles and long posts become paragraph-aligned chunks with the article as `parent_id`; chunking rules are in [RAG and context](06-rag-and-context.md).
- Duplicates are dropped by platform post id and by URL after normalising it (lower-case host, tracking parameters removed). A post that arrives from both Meltwater and the X API becomes one mention, because `mention_id` is derived from the platform and the platform post id, not from the source.
- When a duplicate payload carries newer engagement counts, the mention takes the newest values collected. The snapshot pins whichever values were current when it froze.
- The client's own posts are stored with `is_owned` set so their reaction breakdown can be reported, but they are never labelled or counted as public reaction. Comments on them are.

Re-running the normaliser over the same payloads gives the same rows ([FR-6](01-prd.md#fr-6-ingest-every-source-through-one-path)).

### Hygiene pre-filter

Hygiene scores every new mention with rules and statistics and sets noise aside before any model sees it ([FR-8](01-prd.md#fr-8-set-aside-noise-before-any-model)). The planning assumption is that it removes 20% of mentions.

| Set-aside reason | Rule (daily pass) |
| --- | --- |
| Duplicate | The same `author_hash` posts the same normalised text more than once (cross-posts, repeated comments). The first is kept. |
| Likely bot | `bot_score` of 0.8 or more. The score combines account age, posting rate, near-identical text across different `author_hash` values within minutes, and bursts at odd hours. |
| Off-topic | A mention from YouTube or X that fails the watch's keywords and Boolean query when re-applied in code (Meltwater already applied them to its own export), or a mention in a language outside the watch's `languages`. Owned-account comments are on-topic by tag. |

Set-aside mentions stay in the warehouse with their reason and are never deleted or labelled. They feed the set-aside share in every coverage and limits box. Mentions scoring below 0.8 are labelled and weighted in net sentiment by (1 − `bot_score`); retrieval never returns one scoring 0.5 or more. Hygiene writes through `write_hygiene(batch)`, and its rule version is stored on every row it writes, like a prompt version.

### Embeddings

The embedding job (a Cloud Run job) embeds every retained mention with the self-hosted multilingual-e5-large model: 1,024 dimensions, 512-token input limit. A comment is embedded as `passage: Post: <parent post headline> | Comment: <text>`, because a reply such as "Setuju!" means nothing without its post ([multilingual-e5-large](https://huggingface.co/intfloat/multilingual-e5-large); [RAG and context](06-rag-and-context.md)). Rows are keyed by `mention_id` and embedding model version, so a re-run overwrites nothing.

### Batch labelling

The classifier labels each retained mention for sentiment, aspects, stance, emotion and sarcasm, 50 mentions per request, with the day's mentions in one Vertex AI batch job ([ADR 0008](adr/0008-batch-labelling-50-per-request.md)).

1. **Select.** The classifier selects retained mentions that have no row from the current model and prompt version and are not already in an outstanding job. This makes the step safe to repeat.
2. **Group.** Mentions are grouped by language, then by parent post, into requests of 50, so a request shares context.
3. **Add examples.** For each request, retrieval takes the mean of its 50 embeddings and returns the 30 nearest examples from the gold set's few-shot pool. Held-out items are never eligible.
4. **Build the request.** About 3,000 fixed tokens (label definitions, aspect definitions, one-page policy summary, slang glossary, watch memory) come first, then about 3,900 tokens of examples, then about 5,000 tokens of mentions: about 12,000 in and 3,000 out. Mentions are numbered 1 to 50 inside the request; the job keeps the mapping to `mention_id`, so the model never handles ids.
5. **Submit.** One batch job per watch per day, through the orchestrator's queue (see [Capacity and scaling](#capacity-and-scaling)). Vertex AI batch jobs for Claude can read from and write to BigQuery ([Vertex AI batch for Claude](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/partner-models/claude/batch)), so input and output stay there. Results land in a staging table, never directly in the classification table.
6. **Validate.** Each request's output is checked against the JSON Schema as a whole: exactly 50 records, each number from 1 to 50 once, scores in [−1, +1], aspects only from the watch's list, stance values from `support`, `oppose`, `mixed`, `none`, and emotion values from `anger`, `worry`, `relief`, `approval`, `mockery`, `none`. The sentiment label is derived in code from the score (below −0.2 negative, above +0.2 positive, otherwise neutral), so label and score cannot disagree.
7. **Write.** A valid request is written whole through `write_classifications(batch)` as one merge keyed on `mention_id`, `model_version` and `prompt_version`. Writing the same request twice changes nothing.
8. **Handle invalid output.** An invalid request is resubmitted once, unchanged, in a follow-up batch job ([ADR 0008](adr/0008-batch-labelling-50-per-request.md)). If it fails again, the next follow-up job carries it split into five requests of ten, so one troublesome mention cannot hold back 49 others. Anything still unlabelled when the report run opens goes to the standard-API catch-up; a mention that fails there too is flagged unlabelled, counted in the coverage and limits box and listed for the platform engineer. No request is ever written in part.

The classifier runs at low reasoning effort with model, prompt and settings fixed per version, so a repeat gives the same labels in practice. Low-confidence items join the annotation queue that supplies about 100 new gold-set labels a week, together with editor corrections.

A candidate classifier version, recorded in the release record, labels a seeded 10% of each daily job's requests in addition to the current version. Its rows carry its own `model_version` and are shadow labels: metrics read only the current version until the candidate passes the release gate and becomes current ([Model rollback runbook](runbooks/model-rollback.md)).

### Idempotency

Every daily step can be repeated without changing the result, so a retry is always safe.

| Step | What makes a repeat harmless |
| --- | --- |
| Collect | Raw objects are write-once and new pulls get new names; the normaliser dedupes. |
| Normalise | `mention_id` is deterministic; rows are inserted keyed on (`watch_id`, `mention_id`, `row_sha256`), so a replay adds nothing and an engagement update becomes a new version row that a snapshot can pin. |
| Hygiene | Rows are keyed by `mention_id`, rule version and pass (the daily pass, or the run whose period-wide pass wrote them). |
| Embed | Rows are keyed by `mention_id` and embedding model version. |
| Submit batch | The job id is recorded against the daily execution id; a retried step polls the existing job instead of submitting another. |
| Write labels | Merge on `mention_id`, `model_version`, `prompt_version`; one row per mention per model version. |

The daily pipeline processes everything that landed since the previous day's cut, whatever its `published_at`. A late owned-account comment from three days ago is labelled in the next daily pipeline and counted in its own day.

## The report-day run

A report-day run finalises one period for one watch: it freezes the data, closes the last gaps it can, computes figures, drafts, checks and hands the draft to the editor. A weekly watch's run opens at 07:00 MYT on Monday and covers Monday 00:00 to Sunday 23:59 MYT of the previous week. A monthly watch's run opens at 07:00 MYT on the first working day of the month and covers the previous calendar month. Both put the checked draft with the editor by 10:00 MYT.

```mermaid
flowchart TD
    T["Scheduled start 07:00 MYT"] --> HOLD{"Watch on drift hold?"}
    HOLD -- "yes" --> NR["No run opened, editor told"]
    HOLD -- "no" --> FR["Open run, freeze snapshot"]
    FR --> CC["Completeness check"]
    CC --> CU["Catch-up labelling via standard API, until 08:00"]
    CU --> HY["Period-wide hygiene pass"]
    HY --> SE["Seal snapshot"]
    SE --> AN["Analyst: metrics, spikes, clusters, quotes"]
    AN --> WR["Writer: briefing and eight headlines"]
    WR --> CR{"Critic passes?"}
    CR -- "fail 1 or 2" --> WR
    CR -- "pass" --> ED["Editor review by 10:00 MYT"]
    CR -- "fail 3" --> ED
    ED -- "send back" --> WR
    ED -- "approve or edit" --> RL["Store with snapshot_id, release PDF"]
    RL --> FB["Corrections to gold set and watch memory"]
```

Notice that the snapshot is sealed before any LLM reads it, and that both the critic's third failure and the editor's send-back loop back without touching the snapshot.

### Step deadlines

The workflow holds four checkpoints. They exist to warn early, never to skip a check ([FR-11](01-prd.md#fr-11-run-reports-on-each-watchs-cadence)).

| Time (MYT) | Checkpoint | If missed |
| --- | --- | --- |
| 08:00 | Catch-up labelling stops | Mentions still unlabelled are excluded from figures and stated in the coverage and limits box. |
| 09:30 | Critic has passed, or the third failure is reached | The editor is told the draft is at risk, with the step it is on. The run continues. |
| 10:00 | Draft with the editor | The editor receives the draft as soon as the checks finish, and the miss is logged. |

### 1. Open the run and freeze the snapshot

The orchestrator first checks the watch: it must be active and not on a drift hold. It then opens one run with a new `run_id`, which is also the A2A `contextId` for every task in the run, and freezes a snapshot.

A snapshot pins:

| Pinned item | Why |
| --- | --- |
| Watch id, period start and end (MYT) | Fixes which mentions are in scope. |
| Watch config version | Keywords, aspects, sources and template as approved; a mid-period change is stated ([FR-2](01-prd.md#fr-2-edit-a-watch)). |
| Version of every warehouse table read (mentions, hygiene, classifications, daily aggregates), including the trailing 28 days of daily aggregates | So a figure recomputed later reads exactly the same rows. The mechanism is in [Data model](04-data-model.md). |
| Current classifier `model_version` and `prompt_version`, and the languages that version passed the gate for | Metrics read only labels from this version; a language that missed the gate is reported by volume only (see [R-15](risk-register.md)). |
| Hygiene rule version and embedding model version | Bot scores and retrieval behave as they did on the day. |
| Policy KB version (as of the freeze) | The critic checks claims against what was known then. |
| Metric library version | `run_metric` runs the same tested code on recomputation. |
| Previous approved run and its `snapshot_id` | Period-over-period change compares with what the client was actually told. |
| Agent prompt versions and watch memory version | Every draft traces to the instructions that shaped it. |

The mention set is fixed at the freeze. A mention that lands later, even one published inside the period, is not in this run. It stays in the warehouse but never changes an approved figure, because the next period's change is computed against this run's snapshot, not against refreshed tables.

### 2. Completeness check and catch-up

The completeness check runs in code over every source and every day of the period. It answers three questions and writes the answers to the run record:

1. Did each source land for each day? A source-day with no data is a gap.
2. Is each source-day's volume plausible? A source-day below a quarter of its trailing 28-day median is a warning for the platform engineer. It is stated in the report only if confirmed as a partial pull.
3. Does every retained mention in the period have a label from the current version? Those without one go to catch-up.

Gaps are never filled or estimated; they are stated in the coverage and limits box ([FR-11](01-prd.md#fr-11-run-reports-on-each-watchs-cadence)). If the Meltwater export is missing for any day, the editor is told at once, because that source carries most of the volume.

**Catch-up.** Final-day mentions still in a batch job are labelled through the standard API at full price. The classifier's `classify_catchup` skill cancels the outstanding job and labels its unlabelled mentions with the same requests, model, prompt and examples. The planning bound assumes those mentions are paid once, at standard price: at most US$0.34 a week at planning volume. Mentions that landed after the last daily cut (for example from the 06:00 owned-account pull) get the same daily steps first: normalise, hygiene daily pass, embed, then label. If more than the final day is outstanding, the catch-up is larger and costs more; whatever is still unlabelled at 08:00 MYT is excluded and stated ([R-23](risk-register.md)).

Catch-up labels and their hygiene rows are written under the run's `run_id` and become part of the snapshot.

### 3. Period-wide hygiene pass

Hygiene makes a pass over the whole period, because coordinated bursts and copy-paste waves show only across days. It can raise a `bot_score` and add campaign flags; it never claims who ran a campaign. A mention whose score reaches 0.8 is set aside and leaves the figures, although its label is kept. A monthly run makes the same pass over the month.

**Seal.** After this pass the orchestrator seals the snapshot. From then on nothing can be written into it, and every later step reads only the sealed snapshot.

### 4. Analyst

The analyst (Opus 5.5) produces the findings pack, the writer's only data input, at about 10,000 tokens. It works through a tool loop of about 400,000 input tokens per run.

- **Figures.** It calls `run_metric` for the catalogue below. Each figure in the pack has an id and carries its metric name, `metric_version`, parameters and `snapshot_id`. The analyst chooses which figures matter; it never computes one.
- **Spikes and drivers.** It runs `spike_detection`, then calls `get_events(watch, from, to)` for events dated the spike day or the day before, and searches news in the snapshot. A spike with no match is recorded as "no matched event"; no cause is invented. Drivers may draw on stance and emotion distributions.
- **Themes.** It runs `theme_clusters`; Haiku 5.5 names each cluster from its most central mentions (up to 40 naming calls per weekly run, the planning allowance). Cluster sizes and shares come from the metric, not from the namer.
- **Quotes.** It retrieves candidates with `search_mentions` (metadata filter, `bot_score` below 0.5, hybrid search, rerank, at most two per `author_hash`). It keeps only quotes that resolve to a retained `mention_id` in the snapshot and pass the rule-based identifiability checks the critic also runs. A quote whose mention links to an image or video is marked for the editor's attention ([R-13](risk-register.md)).

The findings pack is schema-validated before the orchestrator accepts it.

### 5. Writer

The writer (Opus 5.5) drafts the briefing and eight headline variants from the findings pack, the template (`get_template`), the style guide (`get_style_guide`), the last two approved reports and the watch memory: about 45,000 tokens in per draft. It never sees raw comments, only the quotes the analyst vetted. Each number in the draft cites a figure id from the pack. The draft is schema-checked (every template section present, a section with no data says so, exactly eight headlines, no em dash in any headline) and saved with `save_draft(run_id, doc)` as a new version; earlier versions are kept.

### 6. Critic loop

The critic (Sonnet 5.5) checks each draft and returns pass or a list of fixes. Countable checks run in code first; the LLM handles the rest.

| Check | How | Kind |
| --- | --- | --- |
| Every number matches the snapshot | Each number is matched to its figure id and recomputed with `run_metric` on the snapshot, compared at the precision shown. An unmatched or differing number fails. | Code; hard fail |
| Every quote exists | Each quote's `mention_id` is looked up in the snapshot; the text must match the stored text after whitespace normalisation. | Code; hard fail |
| No quote identifies anyone | Rules first (handles, phone numbers, email addresses, vehicle plate patterns), then the LLM reads for a named workplace or other identifying detail. | Code and LLM; hard fail |
| Translations are faithful | LLM compares each translation with the original. | LLM |
| Claims match the policy KB | LLM checks each policy claim with `search_policy` and `get_events` as of the snapshot. | LLM |
| Headlines state the dominant sentiment | Code checks count and em dashes; the LLM checks each headline against the dominant sentiment from `sentiment_label_share`. | Code and LLM |
| Coverage and limits box complete | Every required item present, including the voting-intention statement. | Code |

The writer gets at most two rounds of fixes, so a run has at most three drafts and three critic rounds. On a third failure the draft goes to the editor marked as failed, with the critic's notes and every failing number highlighted. A failure the writer cannot fix, such as a findings-pack value that does not recompute from the snapshot, goes to the editor at once in the same way and alerts the platform engineer. Before it goes, any quote the critic found identifying is removed in code and the removal noted, so an identifying quote never reaches the editor's screen.

### 7. Editor and release

The editor receives the checked draft by 10:00 MYT, with the critic's result, and approves, edits or sends it back ([FR-15](01-prd.md#fr-15-approve-edit-or-send-back-every-report)).

- **Approve.** The approval records the editor, the time, the chosen headline and the final text. The approved report is stored with its `snapshot_id` and never overwritten.
- **Edit.** An edit is stored as a new version. An edit that changes a figure or a quote is re-checked against the snapshot by the critic's code checks before the approval completes.
- **Send back.** The editor's notes start a new writer and critic cycle on the same snapshot, with the same two-round limit.

**Release.** The editor releases the approved report as a PDF from the editor console. The console shares it with named client recipients through a sign-in-required link that expires after 30 days, and logs every view and download. No report is sent as an email attachment.

### 8. Feedback

Corrections flow back so the same mistake is not made twice ([FR-17](01-prd.md#fr-17-feed-corrections-back)).

| Correction | Where it goes | When it takes effect |
| --- | --- | --- |
| Editor relabels a mention | Annotation queue; two annotators and the senior adjudicator label it under the usual protocol; it joins the few-shot pool, never the held-out set | Next daily batch after adjudication |
| Editor marks a standing correction | Watch memory | Report crew: the next run of that watch. Classifier: the next daily batch after the new prompt version passes the release gate in staging, because watch memory is part of the classifier's versioned fixed prefix. |
| Send-backs and edits | Logged per watch | A rising trend triggers a prompt review |
| Approved report | Embedded section by section for `search_reports` | The next run's writer and critic grounding |

**Drift check.** Each Monday, 100 mentions are drawn at random from the previous week's classified mentions for a person to label. If agreement falls more than 0.05 below the gate score, the watch goes on drift hold: the editor is told, the hold is written to the audit log, and the next report run does not open. Collection and labelling continue ([FR-10](01-prd.md#fr-10-check-labelling-drift-every-week)).

### Monthly runs

A monthly run takes the same steps over a calendar month. The working-day calendar (weekdays less federal public holidays) is a config table that admins keep. Catch-up covers the month's last day, the hygiene pass covers the month, and the analyst adds month-on-month trend lines from `sentiment_series` by week. The analyst's packet budget is sized for a weekly run, so monthly runs are checked against it when they arrive in Phase 3.

## Named metrics

`run_metric(name, params)` offers only the metrics below. Each is reviewed, tested, versioned code: SQL over the snapshot's table versions, with fixed, seeded post-processing where a method needs it (the bootstrap range, spike scores, cluster assignment). Each takes a `snapshot_id` and returns its result with the metric name, parameters, `snapshot_id` and metric library version, so the critic and any later reader can recompute it. Agents never send SQL ([ADR 0005](adr/0005-rag-never-counts.md)).

**Population.** Unless stated, a metric counts **retained mentions**: `published_at` inside the period, in the sealed snapshot, not set aside by hygiene, not the client's own post, and labelled by the snapshot's classifier version. Sentiment, stance and emotion metrics also leave out mentions in a language that version did not pass the gate for; counts keep them. A news chunk is a mention, as the [glossary](glossary.md) defines it; the coverage box gives news volume as both articles and chunks.

**Net sentiment.** For mention *i* with sentiment score $s_i \in [-1, +1]$, likes $\mathrm{likes}_i$ and bot score $\mathrm{bot}_i$:

$$w_i = \left(1 + \ln(1 + \mathrm{likes}_i)\right) \cdot (1 - \mathrm{bot}_i)$$

$$\text{Net sentiment} = \frac{\sum_i w_i s_i}{\sum_i w_i}$$

Every report shows the unweighted figure beside the weighted one.

| Metric | Inputs (besides `snapshot_id`) | Output | Method |
| --- | --- | --- | --- |
| `mention_count` | Optional filters: platform, `lang`, aspect, day | Count | Count of retained mentions matching the filters. |
| `set_aside_share` | Optional platform | Share of all collected public mentions in the period set aside, in total and by reason (duplicate, likely bot, off-topic), plus the unlabelled share | Set-aside count ÷ all mentions in the period; feeds the coverage and limits box. |
| `net_sentiment_weighted` | Optional filters | Value in [−1, +1]; n | Formula above over retained mentions. |
| `net_sentiment_unweighted` | Optional filters | Value in [−1, +1]; n | Plain mean of `s_i`. |
| `net_sentiment_range` | Same filters as the figure it qualifies | Low and high of the 95% bootstrap range | 2,000 resamples of the retained mentions with replacement, each the same size as the original and each mention keeping its `w_i` and `s_i`; weighted net sentiment on each; the 2.5th and 97.5th percentiles (percentile method). Each draw is taken from a hash of `snapshot_id`, the parameters, the resample number and the draw number, so recomputation gives the same range. |
| `sentiment_label_share` | Optional filters | Weighted and unweighted shares of negative, neutral, positive; the dominant label | Shares of `w_i` (and of count) by label. The dominant sentiment is the label with the largest weighted share. |
| `aspect_share` | Optional platform, `lang` | Per aspect: count, share of retained mentions, low-volume flag | Mentions that name the aspect ÷ retained mentions. A mention can name several aspects, so shares need not sum to 1. |
| `aspect_sentiment` | Aspect; optional platform, `lang` | Weighted and unweighted net sentiment, n, low-volume flag | The net sentiment formula using each mention's sentiment for that aspect, over mentions that name it. |
| `platform_split` | None | Per platform: count, weighted and unweighted net sentiment, low-volume flag | Group retained mentions by `platform`. |
| `language_split` | None | Per language: count, share (the language mix), weighted and unweighted net sentiment, low-volume flag | Group by `lang`. A language the classifier version did not pass the gate for shows count and share only; its sentiment is withheld. |
| `stance_distribution` | Target (`policy` or `govt`); optional aspect | Shares of `support`, `oppose`, `mixed`, `none` | Count shares for `stance_policy` or `stance_govt`, never combined. |
| `emotion_distribution` | Optional aspect | Shares of each emotion value | Count shares. |
| `owned_reactions` | None | Reaction breakdown (Like, Love, Haha, Angry, Sad) as counts and shares across the client's tagged posts; weighted and unweighted net sentiment of comments on them | Sum reactions from the engagement of tagged client posts; net sentiment over comments with `is_owned` set. |
| `low_volume_flag` | A cut (aspect, platform or language) | True when the cut has fewer than 200 mentions | Applied by every split metric to every row it returns. |
| `period_change` | Metric name and parameters | Current value, previous value, difference; flag: comparable, not comparable, or no previous period | Runs the same metric on the previous approved run's snapshot. Not comparable for an aspect whose keywords or definition changed in the period; "no previous period" for a watch's first report. A classifier version change is reported in the coverage box but does not block the comparison. |
| `sentiment_series` | Granularity (day, or week for monthly runs); optional aspect | Per step: count, weighted net sentiment | The same formulas per day or week. |
| `spike_detection` | Series (volume or net sentiment); optional aspect | Spike days with value, baseline median and score | Modified z-score against the trailing 28 days: score = 0.6745 × (x − median) ÷ MAD, where MAD is the median absolute deviation. A day is a spike when the score is above 3.5. If MAD is zero, score = (x − median) ÷ (1.2533 × mean absolute deviation). Sentiment spikes are tested only on days with 200 or more mentions. Not run when fewer than 14 days of history exist; the result says so. |
| `theme_clusters` | Optional aspect | Cluster ids, sizes, shares, the most central mention ids for naming, and the nearest cluster in the previous period with its similarity | Clusters retained mentions' embeddings (pinned embedding model version) in code with a fixed algorithm version and seed, using exact distances rather than the approximate index, so the assignment recomputes. Assignments are written to the warehouse under the run, and sizes and shares are counted in SQL. At most 40 clusters are returned for naming. |
| `coverage_summary` | None | Sources and volume per platform, news as articles and chunks, language mix, set-aside share, data gaps from the completeness check, config and model versions | Assembles the coverage and limits box from the metrics above and the run record. |

The bootstrap and spike settings are conventional ones: 2,000 percentile resamples is a common choice for a 95% range, and a median and MAD baseline is not dragged upward by the very spikes it is looking for, as a mean and standard deviation would be. Both settings live in the metric library, so changing them is a new metric library version, pinned like any other.

## Watch lifecycle

A watch moves through `draft`, `active`, `paused` and `retired`, as the state diagram in the [PRD](01-prd.md#watch-lifecycle) shows. Every way into `active` passes the editor, and only admins move a watch between states.

| Transition | Who | What the system does |
| --- | --- | --- |
| Create (`draft`) | Admin opens it, sets cadence and template | The watch builder (Phase 2; by hand before then) drafts keywords in four languages, aspects and the Meltwater Boolean query, using the policy KB and the Meltwater MCP server. The draft is schema-validated before the editor sees it. It may draft a saved search; no export runs yet. |
| Approve and activate (`draft` to `active`) | Editor approves; admin activates | Records editor, time and config version. Starts the recurring export, the collectors and the daily pipeline from the next cycle. The first live report waits for 300 annotated comments for the watch's aspects (150 few-shot, 150 held-out) and a passing aspect macro-F1 on its own held-out items. |
| Edit (stays `active`) | Admin changes; editor approves | Creates a new config version. The current version keeps running until approval; the approved version applies from the next daily cycle. A run in progress keeps the version its snapshot pinned. |
| Pause (`active` to `paused`) | Admin | No collector call and no run for the watch. The first report after resuming states the paused days as a gap. |
| Resume (`paused` to `active`) | Admin | Collection and runs restart from the next scheduled cycle. |
| Retire (from `active` or `paused`) | Admin | Collection and runs stop for good; the recurring export is disabled. Reports, snapshots and audit records stay readable as retention allows. A retired watch is never reactivated. |

A **drift hold** is a flag, not a state. It stops report runs while collection and labelling continue, and lifts only when a fix (model, prompt or glossary) passes the release gate. After the hold lifts, the editor may ask for a held period's report: the orchestrator opens one run for that period, labelled by the fixed version.

## Models per job

Each job uses the model below, on Vertex AI, at the list prices shown. This is the planned assignment from [ADR 0003](adr/0003-claude-on-vertex-tiered-by-job.md); the Phase 1 bake-off confirms or replaces each row by the rule that follows, and its result will be recorded in this section.

| Job | Model | How it is called | List price per 1M tokens (in / out) | Planning load per week, one watch |
| --- | --- | --- | --- | --- |
| Labelling | Claude Haiku 5.5 | Vertex AI Batch daily; standard API for report-day catch-up | US$0.05 / US$0.25 batch; US$0.10 / US$0.50 standard | 1,600 requests a week at 100,000 mentions; 19.04M input and 4.80M output tokens |
| Cluster naming | Claude Haiku 5.5 | Online | US$0.10 / US$0.50 | 40 × (2,500 / 150) |
| Watch building | Claude Opus 5.5 | Online, per new or changed watch | US$4 / US$20 | Not weekly |
| Analysis | Claude Opus 5.5 | Online, tool loop | US$4 / US$20 | 400,000 in / 30,000 out |
| Writing | Claude Opus 5.5 | Online | US$4 / US$20 | 3 × (45,000 / 8,000) |
| Critic | Claude Sonnet 5.5 | Online | US$2 / US$10 | 3 × (35,000 / 3,000) |
| Embeddings | multilingual-e5-large, self-hosted | Cloud Run job | None | Every retained mention |
| Reranking | [bge-reranker-v2-m3](https://huggingface.co/BAAI/bge-reranker-v2-m3), self-hosted | In the `retrieval-models` service, called only by the `retrieval` server | None | Top 50 to top 10 per query |

About 97% of all tokens are labelling at planning volume. Prices are list prices ([Claude pricing](https://platform.claude.com/docs/en/about-claude/pricing)); every PSI cost figure adds the 10% premium Google Cloud charges on regional endpoints. Online calls put fixed context first for prompt caching, which the cost figures do not count. Embeddings and reranking are self-hosted because Google's data-residency page lists gemini-embedding-001's ML processing commitments only for the US and EU multi-regions ([Google Cloud data residency](https://docs.cloud.google.com/gemini-enterprise-agent-platform/resources/data-residency); [ADR 0004](adr/0004-self-hosted-embeddings-and-reranker.md)).

### Bake-off outcome rule

The bake-off scores Claude models and the Gemini fallback per job. For each job:

1. **Qualify.** A candidate qualifies only if it meets every acceptance target that applies to the job.
   - Labelling and cluster naming: every label target on the 500-item held-out set (sentiment alpha per language at or above the human ceiling, stance alpha, aspect macro-F1 of 0.80 or higher, sarcasm recall of 0.70 or higher).
   - Analyst and writer: on every Phase 1 snapshot replayed through the candidate, all three hard fails pass (numbers, quotes, identifiable quotes), and the editor judges each draft approvable with minor edits only.
   - Critic: on the same replayed drafts, with errors deliberately planted (a changed number, an altered quote, an identifying detail), it flags every planted error.
2. **Respect the region.** A candidate not offered in asia-southeast1 qualifies only with the client's written sign-off for the global endpoint, and never for labelling: Vertex AI batch jobs do not support the global endpoint ([Vertex AI batch for Claude](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/partner-models/claude/batch)).
3. **Choose.** Among qualifiers, the lowest planning cost per weekly run at planning volume wins. The critic must be a different model from the writer, so the two do not share blind spots.
4. **Record.** The winner per job, its scores, `model_version` and `prompt_version` go into this section and the gate record. Any later change is a configuration change that must pass the same gate.

### When a model is unavailable

- **At go-live.** Each model's availability in asia-southeast1 is confirmed. A model not offered there uses the global endpoint only with the client's written sign-off, and only for online calls (batch labelling needs a model offered in the region); otherwise the job uses the evaluated Gemini fallback if it passed the gate ([R-11](risk-register.md)).
- **Errors and quota during a call.** The agent retries with exponential backoff. A failed batch job follows the batch failure row in the table below.
- **Outage through a run.** The orchestrator escalates to the editor and the platform engineer; it never swaps models on its own. The platform engineer may switch a job to a fallback that holds a current gate pass for the same prompt version, as a recorded configuration change ([Model rollback runbook](runbooks/model-rollback.md)). The coverage and limits box states the model used.
- **Pinned versions.** Calls name exact model versions, never aliases, so a provider update cannot change labels silently.

## Failure handling and recovery

Every failure ends in one of three outcomes: retried until it succeeds, stated as a gap, or escalated to a person. None is hidden, and none skips a check.

| Failure | Detection | Behaviour | Who is told |
| --- | --- | --- | --- |
| Meltwater outage or late export | Collector error, or no export for the day by the 04:00 MYT cut; completeness check finds the source-day missing | Retries with exponential backoff three times, then hourly until the next run freezes. The daily pipeline goes ahead with the sources that landed; a late export joins the next daily pipeline. Anything missing at the freeze is a stated gap, never estimated ([R-07](risk-register.md)). | Platform engineer by alert; editor at once on report day if a Meltwater day is missing. [Meltwater outage runbook](runbooks/meltwater-outage.md). |
| Other collector failure | Cloud Run job failure; volume below a quarter of the trailing 28-day median | Same retry policy. A missed owned-account pull is covered by the next one, which re-reads the period. A failed policy-facts check leaves the KB at its last version. | Platform engineer; editor through the coverage and limits box if a gap remains at the freeze. |
| Salt unreadable at ingest | Secret Manager read fails | The collector writes nothing (fails closed) and retries like any collector failure. | Platform engineer. |
| Batch job failure | Job state failed | Resubmitted once as a new job containing only mentions without a current-version label. | Platform engineer. [Batch job failure runbook](runbooks/batch-job-failure.md). |
| Batch job delay | Job not finished when the next day's job is due, or still running at 07:00 MYT on report day | On ordinary days it is left to finish, and the next day's selection skips its mentions. On report day the classifier's `classify_catchup` task cancels it and labels its unlabelled mentions through the standard API until 08:00 MYT; anything left is excluded and stated ([R-23](risk-register.md)). | Platform engineer; editor if mentions stay unlabelled. |
| Vertex AI batch quota full (4 concurrent per project) | Submission refused or queued | The orchestrator holds the submission in its queue and submits when a slot frees, earliest report day first. Evaluation jobs run in staging, a separate project with its own quota. | Platform engineer if a job waits past its slot. |
| Schema-invalid classifier output | Validation fails for a request | Retry once, then split into five requests of ten, then report-day catch-up, then flag what remains unlabelled. Never written in part. | Platform engineer; unlabelled share in the coverage and limits box. Repeated failures on instruction-like text are a prompt-injection signal ([R-20](risk-register.md)). |
| Schema-invalid output from another agent | Validation fails on a findings pack, draft, critic result or watch draft | The agent retries the call twice; then the A2A task fails and the orchestrator retries the task once. An invalid watch draft never reaches the editor. | Platform engineer; editor if the 09:30 MYT checkpoint is at risk. |
| Agent or MCP server unavailable; task times out | A2A task state failed, or no push notification before the step timeout | The orchestrator retries the task once, with backoff, then escalates. Cloud Workflows keeps the step state, so an orchestrator restart resumes at the failed step. | Platform engineer; editor if a checkpoint is missed. |
| Critic fails three times | Third failing round | Draft goes to the editor marked as failed, with notes and failing numbers highlighted; identifying quotes removed in code first. The editor edits (re-checked) or sends back. | Editor; logged per watch. |
| Drift check failure | The `drift-check` job finds the weekly score more than 0.05 below the gate score | Drift hold: the next report run does not open; collection and labelling continue; lifts only when a fix passes the gate ([R-18](risk-register.md)). | Editor at once; audit log entry. |
| Missing days | Completeness check: a source-day without data at the freeze, including paused days | Figures computed on what landed; nothing interpolated; each gap listed by source and day in the coverage and limits box. | Editor through the draft. |
| Re-run from snapshot | Platform engineer starts it after a failed step or a fixed fault | Reuses the same `run_id` and `snapshot_id`; never re-freezes. Steps whose outputs exist are skipped; the rest run again. Metrics give identical figures, because they are deterministic and the bootstrap is seeded. New drafts are new versions; earlier drafts are kept. An approved report is never re-run; a correction after approval is a new report version through the editor. | Platform engineer starts it; editor sees the new draft. |
| Model unavailable | Vertex AI errors persisting past retries | See [When a model is unavailable](#when-a-model-is-unavailable). | Platform engineer and editor. |

## Capacity and scaling

The planning volume is 100,000 mentions a week per watch, with sensitivity cases of 25,000 and 400,000. With the pre-filter removing 20%, labelling at planning volume is 1,600 requests a week, 19.04M input and 4.80M output tokens.

### What grows with volume and what does not

| Grows roughly in line with volume | Stays flat |
| --- | --- |
| Labelling requests, tokens and cost | Report crew tokens and cost: US$3.89 a weekly run at every planning volume |
| Daily batch job duration, and so the chance it is still running at 07:00 MYT | The findings pack (about 10,000 tokens) and the writer's packet (about 45,000 tokens per draft) |
| Embedding job time and vector store size | The classifier request (about 12,000 tokens in), because volume adds requests, not size |
| Warehouse storage and query bytes | Number of batch jobs: one per watch per day |
| Catch-up cost on report day (at most US$0.34 a week at planning volume) | The number of critic rounds (at most three) |
| Spikes, clusters and candidate quotes for the editor to read ([R-22](risk-register.md)) | The draft's length, set by the template |

The report crew stays flat because it reads metric outputs and retrieved comments, never the week's mentions. Reading the week whole would be about 10M tokens per watch-week at planning volume, ten times the 1M-token context window of current Claude models, and about US$40 per read on Opus 5.5 ([RAG and context](06-rag-and-context.md)).

### The 400,000 case

At 400,000 mentions a week, labelling costs US$9.47 a week and the total is US$13.36 a week (US$57.87, RM 236 a month), as planning figures. Behaviour does not change: still one batch job per watch per day, with four times the requests. Two things need watching. A batch job is more likely to use its whole 24-hour window, which enlarges report-day catch-up; and the embedding job runs longer, so it runs as parallel Cloud Run job tasks. The editor's load grows with the number of spikes and themes, not with mentions, and the template keeps the draft the same length.

### Staggering batch jobs across watches

Vertex AI runs 4 concurrent batch requests per project by default ([Vertex AI batch for Claude](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/partner-models/claude/batch)). The orchestrator keeps a queue per project:

1. Each watch's daily job joins the queue when its daily pipeline reaches the submit step.
2. A job is submitted only when fewer than four are running. One slot is kept for follow-up retry jobs whenever three or more watches are active.
3. When several jobs wait, the watch with the earliest next report day goes first, so Sunday's jobs for Monday watches lead.
4. Report-day catch-up uses the standard API, not batch, so it takes no slot.

Three watches fit this pattern. A fourth watch needs a higher quota or further staggering, as the [roadmap](roadmap.md#after-phase-3-candidates-under-consideration) notes. Report-crew calls are online and do not use batch slots, so weekly runs for several watches proceed in parallel on Monday; the editor's reading time, not compute, is then the binding limit ([R-29](risk-register.md)).

## Security and privacy in the design

Privacy rules shape the pipeline rather than sit on top of it. Details are in [Security and threat model](11-security-and-threat-model.md) and [ADR 0009](adr/0009-aggregate-only-reporting.md).

- **Identity removed first.** Author identifiers become `author_hash` before any write, and the collector fails closed without the salt.
- **No path to a person.** Tools return `author_hash` only; retrieval returns at most two results per `author_hash`; no metric or tool groups, lists or filters by author.
- **Comments are untrusted.** Classifier output is schema-checked short codes; the writer never sees raw comments; figures come from SQL, so injected text cannot change a number ([R-20](risk-register.md)).
- **References, not text.** A2A messages carry `run_id`, `snapshot_id` and table versions, never comment text.
- **Least privilege.** Each agent's service account reaches only its own MCP servers; agents hold no credentials; the Meltwater token lives in Secret Manager.
- **Read only.** PSI never posts, replies, reports or flags on any platform.
- **In region.** Every store, the embedding model and the reranker run in asia-southeast1 ([ADR 0002](adr/0002-google-cloud-asia-southeast1-via-mygovcloud.md), [ADR 0004](adr/0004-self-hosted-embeddings-and-reranker.md)).

## Cost summary

At the planning volume of 100,000 mentions a week, one watch costs about US$6.25 a week in model tokens: US$2.37 for labelling and US$3.89 for the report crew, or US$27.10 (RM 111) a month. Per weekly run the report crew is analyst US$2.42, writer US$1.12, critic US$0.33 and cluster naming about US$0.01. Google Cloud infrastructure is a separate planning allowance of US$1,000 a month (about RM 4,080) for up to three watches. All are planning figures; the basis and sensitivity cases are in [Token economics](09-token-economics.md).

## Related documents

- [PRD](01-prd.md): requirements FR-1 to FR-20 and NFR-1 to NFR-10 that this design meets
- [Architecture](03-architecture.md): context, container, deployment and sequence diagrams; interface matrices
- [Data model](04-data-model.md): mention, classification, watch and snapshot schemas
- [MCP tools](05-mcp-tools.md): tool contracts, including `run_metric` and `write_hygiene`
- [RAG and context](06-rag-and-context.md): chunking, retrieval pipeline and context packets
- [Evaluation plan](07-evaluation-plan.md): gold set, human ceiling, release gate and drift check
- [Annotation guidelines](08-annotation-guidelines.md): label definitions
- [Token economics](09-token-economics.md): cost basis, savings and sensitivity
- [Deployment strategy](10-deployment-strategy.md): projects, pipeline, releases
- [Security and threat model](11-security-and-threat-model.md)
- [SLOs and observability](12-slos-and-observability.md)
- [Agents](agents/README.md): [orchestrator](agents/orchestrator.md), [watch builder](agents/watch-builder.md), [hygiene](agents/hygiene.md), [classifier](agents/classifier.md), [analyst](agents/analyst.md), [writer](agents/writer.md), [critic](agents/critic.md)
- ADRs: [0001](adr/0001-licensed-and-official-data-only.md), [0002](adr/0002-google-cloud-asia-southeast1-via-mygovcloud.md), [0003](adr/0003-claude-on-vertex-tiered-by-job.md), [0004](adr/0004-self-hosted-embeddings-and-reranker.md), [0005](adr/0005-rag-never-counts.md), [0006](adr/0006-a2a-between-agents-mcp-for-tools.md), [0007](adr/0007-deterministic-orchestrator-and-hygiene.md), [0008](adr/0008-batch-labelling-50-per-request.md), [0009](adr/0009-aggregate-only-reporting.md)
- Runbooks: [Report day](runbooks/report-day.md), [Batch job failure](runbooks/batch-job-failure.md), [Meltwater outage](runbooks/meltwater-outage.md), [Model rollback](runbooks/model-rollback.md)
- [Roadmap](roadmap.md), [Risk register](risk-register.md), [Glossary](glossary.md)

## Sources

- [Meltwater listening API overview](https://developer.meltwater.com/guides/listening/overview)
- [Claude pricing](https://platform.claude.com/docs/en/about-claude/pricing)
- [Vertex AI batch for Claude](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/partner-models/claude/batch)
- [Google Cloud data residency](https://docs.cloud.google.com/gemini-enterprise-agent-platform/resources/data-residency)
- [multilingual-e5-large](https://huggingface.co/intfloat/multilingual-e5-large)
- [bge-reranker-v2-m3](https://huggingface.co/BAAI/bge-reranker-v2-m3)
