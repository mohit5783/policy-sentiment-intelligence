# Data model

*Status: Development in progress · Not yet deployed · Deployment plan complete · Last updated: December 2026*

PSI keeps its data in five stores, and each has one job: the raw bucket keeps payloads as received, the warehouse (BigQuery) holds everything that is counted, the vector store finds evidence, the policy knowledge base states official facts, and the report store keeps every draft. BigQuery is the single source of truth for numbers; nothing outside it produces a figure. Every warehouse table that feeds a figure is append-only, and a snapshot row pins time cut-offs and versions, so any snapshot can be re-read row for row and every figure recomputed exactly.

## Contents

- [Five stores, one job each](#five-stores-one-job-each)
- [Entity overview](#entity-overview)
- [Identifiers and conventions](#identifiers-and-conventions)
- [Raw bucket](#raw-bucket)
- [Warehouse (BigQuery)](#warehouse-bigquery)
- [How a snapshot makes numbers reproducible](#how-a-snapshot-makes-numbers-reproducible)
- [Postgres: vector store, policy KB, report store](#postgres-vector-store-policy-kb-report-store)
- [Model input and output schemas](#model-input-and-output-schemas)
- [Identity and privacy in the data](#identity-and-privacy-in-the-data)
- [Retention per store](#retention-per-store)
- [Lineage: from raw payload to an approved figure](#lineage-from-raw-payload-to-an-approved-figure)
- [Related documents](#related-documents)
- [Sources](#sources)

## Five stores, one job each

Each store answers one question, and agents reach every store only through an MCP server ([MCP tools](05-mcp-tools.md)). All stores are in asia-southeast1 and defined in Terraform.

| Store | Its one job | Technology and name | Write rule | Reached through |
| --- | --- | --- | --- | --- |
| Raw bucket | Keep every payload as received, for audit and replay | Cloud Storage bucket `psi-<env>-raw`, locked retention policy | Write-once | No MCP server; ingest service accounts only |
| Warehouse | Hold everything that is counted: mentions, classifications, hygiene flags, daily aggregates, runs, snapshots, watch configs | BigQuery dataset `psi`, plus staging dataset `psi_staging` | Append-only | `warehouse` |
| Vector store | Find evidence: embeddings and full-text indexes of mentions, policy chunks, approved report sections and gold-set examples | Cloud SQL for PostgreSQL with pgvector, schema `vectors` | Rebuildable from the other stores | `retrieval` |
| Policy KB | State official facts: the dated event timeline and the official texts | Postgres schema `policy` plus `psi-<env>-docs/policy/` | Append-only; a correction supersedes | `policy-kb` |
| Report store | Keep every draft, every approved version and the snapshot it rests on | Postgres schema `reports` plus `psi-<env>-docs/reports/` | Versions append-only; an approved version never changes | `reports` |

The Cloud SQL instance holds one database, `psi`, with two supporting schemas beside the three stores: `ops` (watch state, watch memory, audit log) and `gold` (the gold set). Each MCP server and job connects as its own database role, granted only the schemas it needs.

The vector store never counts ([ADR 0005](adr/0005-rag-never-counts.md)). Its filter metadata (aspects, `bot_score`) is a copy refreshed from the warehouse, good enough to choose evidence; every quote it finds is checked against the warehouse by `mention_id` before it can reach a report.

## Entity overview

The model has fifteen core entities. Ids link them across stores; there are no foreign keys between BigQuery and Postgres.

```mermaid
erDiagram
    watch ||--|{ watch_config_version : "versioned as"
    watch ||--o{ mention : "matches"
    mention ||--o{ classification : "labelled as"
    mention ||--o{ hygiene_flag : "scored as"
    watch ||--o{ run : "reported in"
    run ||--o| snapshot : "freezes"
    snapshot }o--|| watch_config_version : "pins"
    run ||--o| report : "produces"
    report ||--|{ report_version : "kept as"
    watch ||--o{ policy_event : "timeline"
    watch ||--o{ policy_chunk : "official text"
    watch ||--o{ gold_item : "labelled for"
    gold_item ||--|{ gold_label : "labelled by"
    mention |o--o{ gold_item : "may seed"
    watch ||--o{ watch_memory_entry : "remembers"
    run ||--o{ audit_event : "logs"
    watch {
        string watch_id PK
        string state
    }
    mention {
        string watch_id PK
        string mention_id PK
        string row_sha256 PK
        datetime published_at
        string author_hash
    }
    classification {
        string mention_id PK
        string model_version PK
        string prompt_version PK
    }
    snapshot {
        string snapshot_id PK
        string run_id FK
        timestamp ingest_hwm
        timestamp sealed_at
    }
    report_version {
        string report_id PK
        int version_no PK
    }
```

Notice that a figure can reach a report only through `snapshot`, which pins one config version and, through its cut-offs and version pins, one exact set of mention, classification and hygiene rows.

| Entity | Physical table | Store |
| --- | --- | --- |
| watch | `ops.watches` | Postgres |
| watch_config_version | `psi.watch_configs` | BigQuery |
| mention | `psi.mentions`; its vector in `vectors.mention_vectors` | BigQuery; Postgres |
| classification | `psi.classifications` (staged in `psi_staging.classifier_results`) | BigQuery |
| hygiene_flag | `psi.hygiene_flags` | BigQuery |
| run | `psi.runs` | BigQuery |
| snapshot | `psi.snapshots`, with its rows in `psi.daily_aggregates` | BigQuery |
| report | `reports.reports` | Postgres |
| report_version | `reports.report_versions`; approved sections in `vectors.report_sections` | Postgres |
| policy_event | `policy.policy_events` | Postgres |
| policy_chunk | `vectors.policy_chunks` | Postgres |
| gold_item | `gold.gold_items`; pool items also in `vectors.gold_examples` | Postgres |
| gold_label | `gold.gold_labels` | Postgres |
| watch_memory_entry | `ops.watch_memory` | Postgres |
| audit_event | `ops.audit_log` | Postgres |

## Identifiers and conventions

Ids are deterministic wherever the thing they name is determined, so a retry or re-run computes the same id instead of drawing a new one.

| Id | Format | Illustrative example | Made by |
| --- | --- | --- | --- |
| `mention_id` | `<platform>:<platform post id>`, with `#<n>` for the nth chunk of a long item. For news, the post id is the first 16 hex characters of the SHA-256 of the normalised URL. | `x:1876543210987654321`, `news:3fa9c2d17e0b84a1#2` | Normaliser |
| `run_id` (report run) | `r-<watch_id>-<w or m><period start yyyymmdd>` | `r-fuel_subsidy-w20270104` | Orchestrator |
| Daily execution id | `d-<watch_id>-<MYT date yyyymmdd>`, carried in every `run_id` field of daily work | `d-fuel_subsidy-20270105` | Orchestrator |
| `snapshot_id` | `s-<watch_id>-<w or m><period start yyyymmdd>` | `s-fuel_subsidy-w20270104` | Orchestrator |
| `report_id` | `rep-<watch_id>-<w or m><period start yyyymmdd>` | `rep-fuel_subsidy-w20270104` | `reports` server |
| `batch_id` | ULID of one collector pull | `01JH6Q3V8K2M4N5P7R9S0T1V2W` | Collector |
| `job_id`, `request_id` | Vertex AI batch job id, or `catchup:<run_id>`; a request is `<job_id>/<n>` | `catchup:r-fuel_subsidy-w20270104/12` | Classifier |
| `figure_id`, `quote_id` | `F001`…, `Q01`…, unique within one findings pack | `F007` | Analyst |
| `event_id`, `gold_item_id` | `ev-` or `g-` plus a ULID | `ev-01JH...` | Policy collector; annotation tool |

Because `run_id` and `snapshot_id` derive from the watch, cadence and period start, there is exactly one of each per watch per report day, and a re-run reuses both ([FR-11](01-prd.md#fr-11-run-reports-on-each-watchs-cadence)).

Conventions that hold in every store:

- **Two kinds of time.** System instants (`loaded_at`, `classified_at`, `sealed_at`) are `TIMESTAMP` in BigQuery and `timestamptz` in Postgres. Publication time and period bounds are MYT civil time (`DATETIME` in BigQuery, `timestamp` without time zone in Postgres). MYT is UTC+8 with no daylight saving, so the conversion never loses information.
- **Half-open periods.** A period runs from `period_start` (inclusive) to `period_end` (exclusive). A weekly period is Monday 00:00 to the next Monday 00:00 MYT, the same span as Monday 00:00 to Sunday 23:59.
- **Versions on every derived row.** Each row records the version of the code or prompt that made it: `normaliser_version`, `hygiene_version`, `model_version` and `prompt_version`, `embedding_model`, `metric_version`.
- **Enumerations are lower-case strings** checked by the writing service; Postgres also enforces them with `CHECK` constraints.
- **No author identity beyond `author_hash`.** See [Identity and privacy in the data](#identity-and-privacy-in-the-data).

## Raw bucket

The raw bucket holds every payload exactly as received, apart from account identifiers, so normalisation can always be replayed and every mention traced to a licensed pull ([ADR 0001](adr/0001-licensed-and-official-data-only.md)).

### Object paths

```text
gs://psi-<env>-raw/raw/<source>/<watch_id>/<yyyy>/<mm>/<dd>/<batch_id>.jsonl.gz
```

| Segment | Values | Note |
| --- | --- | --- |
| `<source>` | `meltwater`, `graph_api`, `youtube_api`, `x_api`, `meltwater_stream` | The collector, not the platform. `meltwater_stream` (Phase 3) feeds spike alerts only and is never normalised into `psi.mentions`. |
| `<watch_id>` | e.g. `fuel_subsidy` | Each pull serves one watch: one Meltwater saved search, or one `owned_posts` tag. |
| `<yyyy>/<mm>/<dd>` | MYT date of collection | Not publication: a late comment lands under the day it was collected. |
| `<batch_id>` | ULID | One object per pull. Objects are created with a does-not-exist precondition, so nothing is ever overwritten. |

Policy documents and report files live in a separate bucket, `psi-<env>-docs`, under `policy/<watch_id>/<doc_id>/v<doc_version>.<ext>` and `reports/<watch_id>/<run_id>/`.

### Line format

Each line is one record wrapped in a small envelope. Only the `payload` comes from the source.

```json
{
  "envelope_version": "1",
  "source": "meltwater",
  "watch_id": "fuel_subsidy",
  "batch_id": "01JH6Q3V8K2M4N5P7R9S0T1V2W",
  "collected_at": "2027-01-05T18:31:04Z",
  "collector_version": "collector-meltwater/3",
  "request": {"meltwater_search_id": "<saved search id>", "export_id": "<export id>"},
  "payload": {"note": "the source record as received, with account identifiers replaced"}
}
```

Object metadata carries `record_count` and `payload_sha256`, so the normaliser can prove it read the whole object.

### What collectors change before writing

Collectors replace account identifiers before the first write; everything else lands unchanged. The salt and hashing rules are in [System design](02-system-design.md#author-identifiers-hashed-at-ingest).

| Field in the payload | Written as |
| --- | --- |
| Author's platform user id, handle, display name, profile URL, avatar URL | Removed; one `author_hash` field added |
| Ids, handles or names of other accounts in structured fields (replied-to account, mentioned-account entities) | Each replaced by that account's `author_hash` |
| `@handle` tokens inside post or comment text | Replaced by `@user` |
| News byline names | Removed; no hash, because a byline is not an account |
| Everything else (text, timestamps, counts, URLs of posts, media links, language fields) | Unchanged |

`author_hash` is HMAC-SHA-256, keyed with the environment's salt from Secret Manager, over `<platform>:<stable platform user id>`, written as 64 hex characters. One salt per environment means dev, staging and prod hashes can never be joined. A renamed account keeps one hash. If the salt cannot be read, the collector writes nothing and fails closed. Records with no author carry no hash.

### Write-once retention

The bucket has a retention policy, so no object can be deleted or replaced before its retention period ends. The period is set no longer than the shortest applicable Meltwater licence or platform term, so a write-once object never outlives its permission to be held ([R-14](risk-register.md)). Counsel sets the value ([R-08](risk-register.md)); Terraform applies it, and the policy is locked only after counsel signs it off. A lifecycle rule deletes each object when its period ends.

A duty to delete one item sooner than the bucket's period cannot be met by a write-once bucket. Counsel's review settles whether any source imposes one; if so, the bucket's period is shortened to meet it before the policy is locked.

Only the ingest service accounts touch the bucket: collectors create objects, the normaliser reads them. No MCP server exposes it, and any other principal's read raises an alert ([ADR 0009](adr/0009-aggregate-only-reporting.md)).

## Warehouse (BigQuery)

The warehouse holds every row a figure is computed from. Its tables follow three rules:

1. **Append-only.** Writers insert; nothing updates or deletes a row. The only deletions are partition expiry under the retention period. Any other DML `UPDATE` or `DELETE` on these tables raises an alert from the BigQuery audit logs.
2. **Write time on every row.** Each row records when it was committed (`loaded_at`, `classified_at`, `computed_at`), so "as of" a moment is a filter.
3. **Version on every row.** The code or prompt version that made a row is a column, never implied.

### Partitioning and clustering

| Table | Partitioned by | Clustered by | Why |
| --- | --- | --- | --- |
| `mentions` | `DATETIME_TRUNC(published_at, DAY)` | `watch_id`, `platform`, `lang`, `mention_id` | Every metric reads one watch over one period of MYT days, then splits by platform and language; `mention_id` last speeds the joins. |
| `classifications` | `DATETIME_TRUNC(published_at, DAY)` | `watch_id`, `model_version`, `prompt_version`, `mention_id` | Same partitions as `mentions`, so a join prunes both sides; every read pins one version pair. |
| `hygiene_flags` | `DATETIME_TRUNC(published_at, DAY)` | `watch_id`, `hygiene_version`, `mention_id` | As above, pinned on `hygiene_version`. |
| `daily_aggregates` | `day` | `watch_id`, `snapshot_id` | Series metrics read one snapshot's rows by day. |
| `runs`, `snapshots`, `watch_configs` | None | `watch_id` | A few hundred rows a year; partitioning would add nothing. |

BigQuery partitions on a column or a truncation of it, not on a time-zone conversion. A partition expression such as `DATE(published_at, 'Asia/Kuala_Lumpur')` is therefore not available. The normaliser stores `published_at` as MYT civil time, so each daily partition is exactly one MYT day, the unit periods are made of. The three large tables set `require_partition_filter`, so no query can scan a watch's whole history by accident. Their `partition_expiration_days` is set in Terraform from the retention period.

### `mentions`

One row per version of a mention per watch. A re-collected mention with new engagement counts gets a new row with a new `row_sha256`; a replay of the same payload yields the same `row_sha256`, and the normaliser's insert-only `MERGE` adds nothing ([FR-6](01-prd.md#fr-6-ingest-every-source-through-one-path)).

```sql
CREATE SCHEMA IF NOT EXISTS psi
OPTIONS (location = 'asia-southeast1',
         description = 'PSI warehouse: the single source of truth for numbers');

CREATE TABLE psi.mentions (
  mention_id         STRING    NOT NULL OPTIONS (description = '<platform>:<platform post id>[#<chunk>]. Derived from the platform, not the source, so one post from two sources is one mention.'),
  watch_id           STRING    NOT NULL OPTIONS (description = 'Watch that matched it. A post matched by two watches has rows in each.'),
  source             STRING    NOT NULL OPTIONS (description = 'meltwater | graph_api | youtube_api | x_api: the collector that delivered this version'),
  platform           STRING    NOT NULL OPTIONS (description = 'facebook | instagram | tiktok | x | youtube | news | other'),
  kind               STRING    NOT NULL OPTIONS (description = 'post | comment | article | chunk. A client post is kind = post with is_owned = TRUE.'),
  url                STRING             OPTIONS (description = 'Normalised URL (lower-case host, tracking parameters removed). For dedupe and lineage; never placed in a findings pack or report.'),
  parent_id          STRING             OPTIONS (description = 'mention_id form of the post replied to; for a chunk, the whole article or long post. The parent need not be a stored mention.'),
  parent_title       STRING             OPTIONS (description = 'Headline or first line of the parent, as collected: context for labelling and embedding'),
  chunk_index        INT64     NOT NULL OPTIONS (description = '0 for a whole item; 1..n for paragraph-aligned chunks of a long item'),
  published_at       DATETIME  NOT NULL OPTIONS (description = 'MYT civil time (UTC+8). Decides period membership.'),
  lang               STRING    NOT NULL OPTIONS (description = 'ISO 639-1 code of the dominant language (Manglish = en), from the source field or a language identifier; und if undetermined'),
  text               STRING    NOT NULL OPTIONS (description = 'Text as published, with @handle tokens already replaced by @user at ingest'),
  text_sha256        STRING    NOT NULL OPTIONS (description = 'SHA-256 of text; classifications record which text they labelled'),
  has_media          BOOL      NOT NULL OPTIONS (description = 'Links an image or video. A quote from such a mention is flagged for the editor (R-13).'),
  author_hash        STRING             OPTIONS (description = 'HMAC-SHA-256 of platform and platform user id; NULL when the record names no account'),
  author_signals     STRUCT<
                       account_age_days INT64,
                       follower_bucket  STRING,
                       posts_per_day    NUMERIC
                     >                  OPTIONS (description = 'Bot-scoring inputs only; returned by tools to hygiene alone. Fields are NULL where the source does not supply them.'),
  engagement         STRUCT<
                       likes     INT64,
                       replies   INT64,
                       shares    INT64,
                       reactions STRUCT<like_count INT64, love_count INT64, haha_count INT64,
                                        angry_count INT64, sad_count INT64>
                     > NOT NULL         OPTIONS (description = 'Newest counts collected. likes is the platform like count, or the total of all reactions where the platform reports reactions. Other reaction types stay in the raw payload.'),
  is_owned           BOOL      NOT NULL OPTIONS (description = 'TRUE for a client post carrying the watch owned_posts tag and for every comment on it'),
  row_sha256         STRING    NOT NULL OPTIONS (description = 'SHA-256 over every normalised field above; identical payloads give identical values'),
  collected_at       TIMESTAMP NOT NULL OPTIONS (description = 'When the raw object was written; orders versions of one mention'),
  loaded_at          TIMESTAMP NOT NULL OPTIONS (description = 'When this row was committed; compared with snapshots.ingest_hwm'),
  batch_id           STRING    NOT NULL,
  raw_uri            STRING    NOT NULL OPTIONS (description = 'gs:// path of the raw object'),
  raw_line           INT64     NOT NULL OPTIONS (description = '1-based line in the raw object; chunks of one item share it'),
  normaliser_version STRING    NOT NULL,
  PRIMARY KEY (watch_id, mention_id, row_sha256) NOT ENFORCED
)
PARTITION BY DATETIME_TRUNC(published_at, DAY)
CLUSTER BY watch_id, platform, lang, mention_id
OPTIONS (
  require_partition_filter = TRUE,
  description = 'One row per version of a mention per watch. Append-only.'
);
```

The client's own posts are stored so `owned_reactions` can read their reaction breakdown; they are never labelled or counted as public reaction. Comments on them are.

### `classifications`

One row per mention per classifier version (`model_version` plus `prompt_version`). The classifier's validated results land first in a staging table; `write_classifications(batch)` then runs one insert-only `MERGE` per request.

```sql
CREATE TABLE psi.classifications (
  watch_id         STRING    NOT NULL,
  mention_id       STRING    NOT NULL,
  published_at     DATETIME  NOT NULL OPTIONS (description = 'Copied from mentions so joins prune the same partitions'),
  model_version    STRING    NOT NULL OPTIONS (description = 'Exact Vertex AI model version called; never an alias'),
  prompt_version   STRING    NOT NULL OPTIONS (description = 'Git tag of the classifier bundle: prompt, label definitions, glossary, settings, watch memory'),
  text_sha256      STRING    NOT NULL OPTIONS (description = 'Hash of the mention text that was labelled'),
  sentiment_score  NUMERIC   NOT NULL OPTIONS (description = 'In [-1, +1], two decimal places: the s code divided by 100'),
  sentiment_label  STRING    NOT NULL OPTIONS (description = 'Derived in code from the score: < -0.2 negative, > +0.2 positive, otherwise neutral'),
  aspects          ARRAY<STRUCT<aspect STRING, sentiment_score NUMERIC, sentiment_label STRING>>
                             OPTIONS (description = 'Aspects named, each with its own score and derived label; names from the watch config. Empty when none.'),
  stance_policy    STRING    NOT NULL OPTIONS (description = 'support | oppose | mixed | none'),
  stance_govt      STRING    NOT NULL OPTIONS (description = 'support | oppose | mixed | none. Never merged with stance_policy.'),
  emotion          STRING    NOT NULL OPTIONS (description = 'anger | worry | relief | approval | mockery | none'),
  sarcasm          BOOL      NOT NULL,
  confidence       NUMERIC   NOT NULL OPTIONS (description = 'Model-reported, in [0, 1]; low values feed the annotation queue'),
  is_shadow        BOOL      NOT NULL OPTIONS (description = 'TRUE for rows from a candidate version labelling a seeded 10% of requests; no metric reads them'),
  label_path       STRING    NOT NULL OPTIONS (description = 'batch (daily Vertex AI batch job) | online (report-day catch-up, standard API)'),
  job_id           STRING    NOT NULL,
  request_id       STRING    NOT NULL OPTIONS (description = '<job_id>/<n>: the request of up to 50 mentions'),
  item_index       INT64     NOT NULL OPTIONS (description = 'Number 1..50 the mention had inside the request'),
  run_id           STRING    NOT NULL OPTIONS (description = 'Daily execution id, or the report run_id for catch-up rows'),
  classified_at    TIMESTAMP NOT NULL OPTIONS (description = 'Commit time; compared with snapshots.sealed_at'),
  PRIMARY KEY (watch_id, mention_id, model_version, prompt_version) NOT ENFORCED
)
PARTITION BY DATETIME_TRUNC(published_at, DAY)
CLUSTER BY watch_id, model_version, prompt_version, mention_id
OPTIONS (
  require_partition_filter = TRUE,
  description = 'One row per mention per classifier version. Written only by write_classifications.'
);

-- Decoded, validated results of one request, staged before the merge.
-- Same columns as psi.classifications, with staged_at in place of classified_at.
CREATE TABLE psi_staging.classifier_results (
  watch_id STRING NOT NULL, mention_id STRING NOT NULL, published_at DATETIME NOT NULL,
  model_version STRING NOT NULL, prompt_version STRING NOT NULL, text_sha256 STRING NOT NULL,
  sentiment_score NUMERIC NOT NULL, sentiment_label STRING NOT NULL,
  aspects ARRAY<STRUCT<aspect STRING, sentiment_score NUMERIC, sentiment_label STRING>>,
  stance_policy STRING NOT NULL, stance_govt STRING NOT NULL, emotion STRING NOT NULL,
  sarcasm BOOL NOT NULL, confidence NUMERIC NOT NULL, is_shadow BOOL NOT NULL,
  label_path STRING NOT NULL, job_id STRING NOT NULL, request_id STRING NOT NULL,
  item_index INT64 NOT NULL, run_id STRING NOT NULL,
  staged_at TIMESTAMP NOT NULL
)
PARTITION BY DATE(staged_at)
CLUSTER BY request_id
OPTIONS (partition_expiration_days = 30);

-- write_classifications(batch), once per request. Insert-only: the canonical key is
-- (mention_id, model_version, prompt_version), scoped to the request's watch, so
-- writing the same request twice changes nothing.
MERGE psi.classifications AS t
USING (SELECT * FROM psi_staging.classifier_results
       WHERE request_id = @request_id AND DATE(staged_at) >= @staged_from) AS s
ON  t.watch_id = @watch_id
AND t.published_at BETWEEN @min_published_at AND @max_published_at   -- partition pruning
AND t.mention_id = s.mention_id
AND t.model_version = s.model_version
AND t.prompt_version = s.prompt_version
WHEN NOT MATCHED THEN
  INSERT (watch_id, mention_id, published_at, model_version, prompt_version, text_sha256,
          sentiment_score, sentiment_label, aspects, stance_policy, stance_govt, emotion,
          sarcasm, confidence, is_shadow, label_path, job_id, request_id, item_index,
          run_id, classified_at)
  VALUES (s.watch_id, s.mention_id, s.published_at, s.model_version, s.prompt_version,
          s.text_sha256, s.sentiment_score, s.sentiment_label, s.aspects, s.stance_policy,
          s.stance_govt, s.emotion, s.sarcasm, s.confidence, s.is_shadow, s.label_path,
          s.job_id, s.request_id, s.item_index, s.run_id, CURRENT_TIMESTAMP());
```

A request is merged only when every item passed the schema and its numbers map back to exactly the input mentions ([ADR 0008](adr/0008-batch-labelling-50-per-request.md)). Batch job inputs and outputs also stay in `psi_staging`, as Vertex AI reads Claude batch input from BigQuery and writes results back to it ([Vertex AI batch for Claude](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/partner-models/claude/batch)). Staging is scratch: its partitions expire, and nothing reads it for a figure.

When a classifier version is promoted, it labels the open period and the trailing 28 days in the following daily batches, so a snapshot never needs two versions to cover its period or its series.

### `hygiene_flags`

Hygiene writes one row per mention per pass through `write_hygiene(batch)`. The newest row at or before the seal wins.

```sql
CREATE TABLE psi.hygiene_flags (
  watch_id          STRING    NOT NULL,
  mention_id        STRING    NOT NULL,
  published_at      DATETIME  NOT NULL OPTIONS (description = 'Copied from mentions for partition pruning'),
  hygiene_version   STRING    NOT NULL OPTIONS (description = 'Git tag of the hygiene rule set'),
  pass              STRING    NOT NULL OPTIONS (description = 'daily | catchup | period (report-day period-wide pass)'),
  bot_score         NUMERIC   NOT NULL OPTIONS (description = '0..1, three decimal places. >= 0.8 is set aside as likely_bot; retrieval keeps < 0.5.'),
  set_aside         BOOL      NOT NULL,
  set_aside_reason  STRING             OPTIONS (description = 'duplicate | likely_bot | off_topic; NULL when retained'),
  flags             ARRAY<STRING>      OPTIONS (description = 'Signal codes that fired: new_account, high_post_rate, low_followers, near_identical_text, odd_hour_burst, copy_paste_wave'),
  burst_id          STRING             OPTIONS (description = 'Groups mentions judged part of one coordinated burst. Internal key; names no campaign and no account.'),
  run_id            STRING    NOT NULL OPTIONS (description = 'Daily execution id, or the report run_id'),
  computed_at       TIMESTAMP NOT NULL OPTIONS (description = 'Commit time; compared with snapshots.sealed_at'),
  PRIMARY KEY (watch_id, mention_id, hygiene_version, computed_at) NOT ENFORCED
)
PARTITION BY DATETIME_TRUNC(published_at, DAY)
CLUSTER BY watch_id, hygiene_version, mention_id
OPTIONS (require_partition_filter = TRUE);
```

The logical classification record includes `bot_score`. Physically it lives here, because hygiene owns it and the period-wide pass can raise it after labelling; the as-of function below joins it back, so a metric sees the logical record.

### `daily_aggregates`

Daily aggregates are written once, at the seal, for one snapshot. They cover the period and the trailing 28 days before it, the baseline that `spike_detection` and `sentiment_series` read. Each row is a cache of named metrics over that snapshot: the critic recomputes from base rows, never from this table.

```sql
CREATE TABLE psi.daily_aggregates (
  snapshot_id           STRING  NOT NULL,
  watch_id              STRING  NOT NULL,
  day                   DATE    NOT NULL OPTIONS (description = 'MYT calendar day'),
  platform              STRING  NOT NULL,
  lang                  STRING  NOT NULL,
  aspect                STRING  NOT NULL OPTIONS (description = 'An aspect from the pinned config, or * for mention-level figures'),
  mentions_total        INT64   NOT NULL OPTIONS (description = 'All mentions in the cell, set aside or not; client posts excluded'),
  set_aside_duplicate   INT64   NOT NULL,
  set_aside_likely_bot  INT64   NOT NULL,
  set_aside_off_topic   INT64   NOT NULL,
  retained              INT64   NOT NULL,
  unlabelled            INT64   NOT NULL OPTIONS (description = 'Retained but with no row from the pinned classifier version'),
  sum_w                 NUMERIC NOT NULL OPTIONS (description = 'Sum of w_i over labelled retained mentions'),
  sum_ws                NUMERIC NOT NULL OPTIONS (description = 'Sum of w_i * s_i. Net sentiment of any union of cells is SUM(sum_ws) / SUM(sum_w).'),
  sum_s                 NUMERIC NOT NULL OPTIONS (description = 'Sum of s_i, for the unweighted figure'),
  n_labelled            INT64   NOT NULL,
  label_counts          STRUCT<negative INT64, neutral INT64, positive INT64> NOT NULL,
  stance_policy_counts  STRUCT<support INT64, oppose INT64, mixed INT64, none INT64> NOT NULL,
  stance_govt_counts    STRUCT<support INT64, oppose INT64, mixed INT64, none INT64> NOT NULL,
  emotion_counts        STRUCT<anger INT64, worry INT64, relief INT64, approval INT64,
                               mockery INT64, none INT64> NOT NULL,
  sarcasm_count         INT64   NOT NULL,
  owned_reactions       STRUCT<like_count INT64, love_count INT64, haha_count INT64,
                               angry_count INT64, sad_count INT64> OPTIONS (description = 'Client posts only; set on aspect = * rows'),
  metric_library_version STRING NOT NULL,
  computed_at           TIMESTAMP NOT NULL,
  PRIMARY KEY (snapshot_id, day, platform, lang, aspect) NOT ENFORCED
)
PARTITION BY day
CLUSTER BY watch_id, snapshot_id;
```

Sums, not ratios, are stored so cells combine exactly: a week, a platform or a language is a sum of cells, then one division.

### `runs`

One row per state change of a run. The current state is the newest row. A re-run keeps `run_id` and adds one to `attempt`.

```sql
CREATE TABLE psi.runs (
  run_id              STRING    NOT NULL,
  attempt             INT64     NOT NULL OPTIONS (description = '1 for the first execution; a re-run adds 1'),
  watch_id            STRING    NOT NULL,
  cadence             STRING    NOT NULL OPTIONS (description = 'weekly | monthly'),
  period_start        DATETIME  NOT NULL OPTIONS (description = 'MYT, inclusive'),
  period_end          DATETIME  NOT NULL OPTIONS (description = 'MYT, exclusive'),
  snapshot_id         STRING    NOT NULL,
  state               STRING    NOT NULL OPTIONS (description = 'opened | frozen | sealed | analysing | drafting | checking | editor_review | approved | failed'),
  event_at            TIMESTAMP NOT NULL,
  ingest_hwm          TIMESTAMP          OPTIONS (description = 'Set on the frozen row only, so a re-run before the seal reuses the same cut'),
  workflow_execution  STRING    NOT NULL OPTIONS (description = 'Cloud Workflows execution name'),
  detail              JSON               OPTIONS (description = 'Ids, versions and counts only: on the frozen row, every pin chosen at the freeze. Never comment text.'),
  PRIMARY KEY (run_id, attempt, state, event_at) NOT ENFORCED
)
CLUSTER BY watch_id, run_id;
```

A watch on drift hold opens no run, so there is no held state here; the hold lives on `ops.watches`.

### `snapshots`

One row per snapshot, written once at the seal and never changed. It holds every pin a metric needs to read the same rows again. Section [How a snapshot makes numbers reproducible](#how-a-snapshot-makes-numbers-reproducible) shows how the pins are used.

```sql
CREATE TABLE psi.snapshots (
  snapshot_id              STRING    NOT NULL,
  run_id                   STRING    NOT NULL,
  watch_id                 STRING    NOT NULL,
  cadence                  STRING    NOT NULL,
  period_start             DATETIME  NOT NULL OPTIONS (description = 'MYT, inclusive'),
  period_end               DATETIME  NOT NULL OPTIONS (description = 'MYT, exclusive'),
  series_start             DATETIME  NOT NULL OPTIONS (description = 'period_start less 28 days: first day of the trailing daily aggregates'),
  ingest_hwm               TIMESTAMP NOT NULL OPTIONS (description = 'Ingest high-water mark: mentions rows with loaded_at <= this are in the snapshot. Fixed at the freeze.'),
  sealed_at                TIMESTAMP NOT NULL OPTIONS (description = 'classifications and hygiene_flags rows committed at or before this are in the snapshot'),
  watch_config_version     INT64     NOT NULL,
  model_version            STRING    NOT NULL,
  prompt_version           STRING    NOT NULL,
  gate_langs               ARRAY<STRING>      OPTIONS (description = 'Languages this classifier version passed the release gate for; others are reported by volume only'),
  hygiene_version          STRING    NOT NULL,
  embedding_model          STRING    NOT NULL OPTIONS (description = 'Model name and image digest the run retrieves with'),
  metric_library_version   STRING    NOT NULL OPTIONS (description = 'Fixes the metric_version of every named metric; old versions are kept'),
  policy_kb_as_of          TIMESTAMP NOT NULL OPTIONS (description = 'Policy KB rows recorded at or before this are what claims are checked against'),
  watch_memory_version     INT64     NOT NULL,
  agent_prompt_versions    JSON      NOT NULL OPTIONS (description = 'Prompt versions of analyst, writer, critic and cluster namer'),
  previous_run_id          STRING             OPTIONS (description = 'Previous approved run of this watch; NULL for a first report'),
  previous_snapshot_id     STRING,
  mention_set_fingerprint  INT64     NOT NULL OPTIONS (description = 'BIT_XOR of FARM_FINGERPRINT(mention_id || row_sha256) over the as-of mention set; checked before any recomputation'),
  counts                   STRUCT<in_period INT64, retained INT64, labelled INT64, unlabelled INT64> NOT NULL,
  completeness             JSON      NOT NULL OPTIONS (description = 'Source-day gaps and low-volume warnings from the completeness check, as ids and counts'),
  sealed_by                STRING    NOT NULL OPTIONS (description = 'Orchestrator service account'),
  PRIMARY KEY (snapshot_id) NOT ENFORCED
)
CLUSTER BY watch_id;
```

### `watch_configs`

One row per approved config version. A draft awaiting approval lives in `ops.watches.draft_config` and is written here only when the editor approves it, so every row in this table is an approved version ([FR-2](01-prd.md#fr-2-edit-a-watch)).

```sql
CREATE TABLE psi.watch_configs (
  watch_id             STRING    NOT NULL,
  config_version       INT64     NOT NULL OPTIONS (description = '1, 2, 3 ... per watch; never reused'),
  cadence              STRING    NOT NULL OPTIONS (description = 'weekly | monthly'),
  languages            ARRAY<STRING>,
  aspects              ARRAY<STRING>      OPTIONS (description = 'Order fixes the classifier aspect codes a1..aN for this version'),
  keywords             JSON      NOT NULL OPTIONS (description = '{lang: [terms]} with a list for every language in languages'),
  meltwater_search_id  STRING    NOT NULL,
  boolean_query        STRING    NOT NULL OPTIONS (description = 'The Meltwater Boolean query as approved'),
  owned_posts_tag      STRING    NOT NULL OPTIONS (description = 'e.g. tag:fuel_subsidy'),
  report_template      STRING    NOT NULL OPTIONS (description = 'e.g. weekly_briefing_v1'),
  config_yaml          STRING    NOT NULL OPTIONS (description = 'The YAML exactly as the editor approved it'),
  drafted_by           STRING    NOT NULL OPTIONS (description = 'watch_builder | admin'),
  changed_by           STRING    NOT NULL OPTIONS (description = 'SSO principal of the admin who made the change'),
  change_summary       STRING    NOT NULL,
  approved_by          STRING    NOT NULL OPTIONS (description = 'SSO principal of the approving editor'),
  approved_at          TIMESTAMP NOT NULL,
  effective_from       DATE      NOT NULL OPTIONS (description = 'First MYT day of the version: the next daily cycle after approval'),
  PRIMARY KEY (watch_id, config_version) NOT ENFORCED
)
CLUSTER BY watch_id;
```

## How a snapshot makes numbers reproducible

A figure is reproducible because three things never move: the rows (append-only), the cut-offs that select them (`ingest_hwm`, `sealed_at`) and the versions that select among them (model, prompt, hygiene, config, metric library). The `snapshots` row records all three.

### Freeze, then seal

The snapshot is fixed in two steps, because labels and hygiene scores for the period are finished after the run opens ([System design](02-system-design.md#the-report-day-run)).

| Moment | What is fixed | Where it is recorded |
| --- | --- | --- |
| Freeze (07:00 MYT) | `snapshot_id`; the period; `ingest_hwm`, taken after the normaliser has committed every raw object written before the freeze; watch config version; classifier version and gate languages; `hygiene_version`; `embedding_model`; metric library version; `policy_kb_as_of`; watch memory version; previous approved run | `runs` row with `state = 'frozen'`; the pins in its `detail` |
| Catch-up and period-wide pass | Labels and hygiene rows for retained mentions still missing them, each carrying the report `run_id` | `classifications`, `hygiene_flags` |
| Seal | `sealed_at`, taken only after every task writing rows for the period has reported completion; counts; `mention_set_fingerprint`; daily aggregates | One `snapshots` row; `daily_aggregates` rows |

Nothing reads "as of snapshot" before the seal. A mention loaded after `ingest_hwm`, even one published inside the period, belongs to no report for that period. A label or hygiene row committed after `sealed_at` does not change the snapshot.

### Reading as of a snapshot

Every named metric reads through one table function. The `warehouse` server looks up the snapshot, binds its pins as query parameters and runs the metric's SQL from the pinned metric library version. Agents send only the metric name and its filters ([ADR 0005](adr/0005-rag-never-counts.md)).

```sql
CREATE OR REPLACE TABLE FUNCTION psi.mentions_as_of(
  p_watch_id        STRING,
  p_from            DATETIME,   -- period_start, or series_start for series metrics
  p_to              DATETIME,   -- period_end (exclusive)
  p_ingest_hwm      TIMESTAMP,
  p_sealed_at       TIMESTAMP,
  p_model_version   STRING,
  p_prompt_version  STRING,
  p_hygiene_version STRING
)
AS (
  WITH m AS (                    -- newest version of each mention loaded by the freeze
    SELECT *
    FROM psi.mentions
    WHERE watch_id = p_watch_id
      AND published_at >= p_from AND published_at < p_to
      AND loaded_at <= p_ingest_hwm
    QUALIFY ROW_NUMBER() OVER (
      PARTITION BY mention_id ORDER BY collected_at DESC, loaded_at DESC) = 1
  ),
  h AS (                         -- newest hygiene row of the pinned rules, by the seal
    SELECT mention_id, bot_score, set_aside, set_aside_reason
    FROM psi.hygiene_flags
    WHERE watch_id = p_watch_id
      AND published_at >= p_from AND published_at < p_to
      AND hygiene_version = p_hygiene_version
      AND computed_at <= p_sealed_at
    QUALIFY ROW_NUMBER() OVER (
      PARTITION BY mention_id ORDER BY computed_at DESC) = 1
  ),
  c AS (                         -- the one label of the pinned version, by the seal
    SELECT *
    FROM psi.classifications
    WHERE watch_id = p_watch_id
      AND published_at >= p_from AND published_at < p_to
      AND model_version = p_model_version
      AND prompt_version = p_prompt_version
      AND NOT is_shadow
      AND classified_at <= p_sealed_at
    QUALIFY ROW_NUMBER() OVER (
      PARTITION BY mention_id ORDER BY classified_at, request_id) = 1
  )
  SELECT
    m.mention_id, m.platform, m.kind, m.lang, m.published_at,
    m.is_owned, m.has_media, m.parent_id, m.chunk_index,
    COALESCE(m.engagement.likes, 0)   AS likes,
    m.engagement.reactions            AS reactions,
    h.bot_score, h.set_aside, h.set_aside_reason,
    c.sentiment_score, c.sentiment_label, c.aspects,
    c.stance_policy, c.stance_govt, c.emotion, c.sarcasm,
    c.model_version IS NOT NULL       AS labelled
  FROM m
  LEFT JOIN h USING (mention_id)
  LEFT JOIN c USING (mention_id)
);
```

A named metric then reads the function with the pins bound. This is `net_sentiment_weighted`; the unweighted figure is the same query with `AVG(s)`.

```sql
-- Named metric net_sentiment_weighted (metric_version from the pinned library).
-- @watch_id .. @gate_langs come from the snapshot row; @platform and @lang are
-- the agent's optional filters (NULL = all).
SELECT
  SAFE_DIVIDE(SUM(w * s), SUM(w)) AS value,   -- NUMERIC arithmetic: exact and order-independent
  COUNT(*)                        AS n
FROM (
  SELECT
    CAST((1 + LN(1 + likes)) * (1 - CAST(bot_score AS FLOAT64)) AS NUMERIC) AS w,
    sentiment_score AS s
  FROM psi.mentions_as_of(@watch_id, @period_start, @period_end, @ingest_hwm,
                          @sealed_at, @model_version, @prompt_version,
                          @hygiene_version)
  WHERE set_aside = FALSE                  -- retained (a mention with no hygiene row is excluded)
    AND labelled                           -- by the pinned classifier version
    AND lang IN UNNEST(@gate_langs)        -- languages that passed the gate
    AND NOT (kind = 'post' AND is_owned)   -- never the client's own words
    AND (@platform IS NULL OR platform = @platform)
    AND (@lang IS NULL OR lang = @lang)
);
```

This is the weighting the PRD sets: w_i = (1 + ln(1 + likes_i)) · (1 − bot_i), and net sentiment = Σ w_i s_i / Σ w_i. The population matches the one defined in [Named metrics](02-system-design.md#named-metrics).

### What makes the recomputation exact

| Risk to an exact match | How the model removes it |
| --- | --- |
| A late row or a later engagement update | `loaded_at <= ingest_hwm` and newest version by `collected_at` |
| A later hygiene pass or a stray label write | `computed_at` and `classified_at` at or before `sealed_at` |
| Two classifier versions, or canary rows | One pinned version pair; `is_shadow` rows excluded |
| Floating-point sums that vary with execution order | Each weight is cast to `NUMERIC` per row, so the sum is exact in any order |
| Random resampling in `net_sentiment_range`, seeded algorithms in `theme_clusters` | Seeds derived from `snapshot_id`; algorithm versions fixed by the metric library |
| A metric's SQL changing later | `metric_library_version` pinned; every `metric_version` is kept |
| Display rounding | The critic compares at the precision the draft shows ([System design](02-system-design.md#6-critic-loop)) |

Before recomputing any figure, the `warehouse` server recomputes `mention_set_fingerprint` and `counts`. If they differ, it reports which, rather than returning a different number. The one sanctioned cause is partition expiry under the retention period: after that, the approved report keeps its findings pack, but its figures can no longer be recomputed.

### Re-runs

A re-run reuses `run_id` and `snapshot_id`; `runs.attempt` goes up by one ([System design](02-system-design.md#failure-handling-and-recovery)).

1. If a `snapshots` row exists, the run is sealed: the re-run reads it and never re-freezes.
2. If the run froze but did not seal, the re-run takes `ingest_hwm` and every pin from the `frozen` row's `detail`, finishes catch-up and the period-wide pass, then seals.
3. Steps whose outputs exist (a findings pack, a passed draft) are skipped; new drafts become new versions in `reports.report_versions`.
4. An approved report is never re-run.

## Postgres: vector store, policy KB, report store

One Cloud SQL for PostgreSQL instance on a private IP holds the vector store, the policy KB tables and the report store, each in its own schema, plus the `ops` and `gold` schemas.

```sql
CREATE EXTENSION IF NOT EXISTS vector;
CREATE SCHEMA vectors;   -- vector store
CREATE SCHEMA policy;    -- policy KB tables
CREATE SCHEMA reports;   -- report store
CREATE SCHEMA ops;       -- watch state, watch memory, audit log
CREATE SCHEMA gold;      -- gold set
```

### Vector store: shared rules

Every vector table uses the same pattern:

- `embedding vector(1024)` from multilingual-e5-large, which produces 1,024-dimension vectors and takes `query:` and `passage:` prefixes ([multilingual-e5-large](https://huggingface.co/intfloat/multilingual-e5-large)). Passages are written in the form set out in [RAG and context](06-rag-and-context.md).
- `embedding_model` (model name plus image digest) on every row and in the key, so a new model adds rows beside the old and one search never mixes versions.
- An HNSW index with cosine distance (`vector_cosine_ops`), built with `m = 16, ef_construction = 64` as starting values and tuned against the retrieval target of recall@10 ≥ 0.85.
- A generated `tsvector` column with a GIN index for the full-text half of hybrid search, ranked with `ts_rank_cd`. The `simple` configuration keeps every token, so short Malay forms such as "x" and "tak" stay searchable. Chinese text has no spaces, so the embedding job writes a word-segmented copy into `fts_tokens`; other languages leave it NULL.

### `vectors.mention_vectors`

One row per retained mention per embedding model, partitioned by watch, then by month of publication.

```sql
CREATE TABLE vectors.mention_vectors (
  watch_id         text         NOT NULL,
  published_at     timestamp    NOT NULL,  -- MYT civil time, same value as psi.mentions
  mention_id       text         NOT NULL,
  embedding_model  text         NOT NULL,  -- model name + image digest
  platform         text         NOT NULL,
  lang             text         NOT NULL,
  aspects          text[]       NOT NULL DEFAULT '{}',  -- from the current classifier version; filter only
  bot_score        numeric(4,3) NOT NULL,              -- newest hygiene score; filter keeps < 0.5
  set_aside        boolean      NOT NULL DEFAULT false,-- set if a later pass sets the mention aside
  author_hash      text,                               -- for the cap of two results per author_hash
  text             text         NOT NULL,              -- mention text as in the warehouse (display and rerank)
  fts_tokens       text,                               -- word-segmented copy for Chinese; NULL otherwise
  fts              tsvector     GENERATED ALWAYS AS
                     (to_tsvector('simple'::regconfig, coalesce(fts_tokens, text))) STORED,
  embedding        vector(1024) NOT NULL,
  meta_updated_at  timestamptz  NOT NULL,              -- last refresh of aspects, bot_score, set_aside
  PRIMARY KEY (watch_id, published_at, mention_id, embedding_model)
) PARTITION BY LIST (watch_id);

-- One partition per watch, sub-partitioned by month. The embedding job creates
-- next month's partition before the month starts.
CREATE TABLE vectors.mention_vectors_fuel_subsidy
  PARTITION OF vectors.mention_vectors FOR VALUES IN ('fuel_subsidy')
  PARTITION BY RANGE (published_at);

CREATE TABLE vectors.mention_vectors_fuel_subsidy_2027_01
  PARTITION OF vectors.mention_vectors_fuel_subsidy
  FOR VALUES FROM ('2027-01-01 00:00') TO ('2027-02-01 00:00');

-- Created on the parent, so every partition gets its own index.
CREATE INDEX mention_vectors_hnsw   ON vectors.mention_vectors
  USING hnsw (embedding vector_cosine_ops) WITH (m = 16, ef_construction = 64);
CREATE INDEX mention_vectors_fts    ON vectors.mention_vectors USING gin (fts);
CREATE INDEX mention_vectors_aspect ON vectors.mention_vectors USING gin (aspects);
CREATE INDEX mention_vectors_filter ON vectors.mention_vectors (lang, platform, bot_score);
```

Partitioning by watch and month does three jobs. Every search filters one watch and a date range, so the planner prunes to one or two partitions and each HNSW graph stays small. Retention drops whole months with `DETACH PARTITION` and `DROP TABLE` instead of mass deletes. Retiring a watch, once retention allows, drops one partition tree.

The retrieval metadata filter maps directly onto these columns:

```sql
WHERE watch_id = $1
  AND published_at >= $2 AND published_at < $3      -- prunes partitions
  AND embedding_model = $4                          -- one model per search
  AND ($5::text   IS NULL OR lang = $5)
  AND ($6::text   IS NULL OR platform = $6)
  AND ($7::text   IS NULL OR aspects @> ARRAY[$7])
  AND bot_score < 0.5
  AND NOT set_aside
```

### `vectors.policy_chunks`

Official texts split by clause or section. A changed text is a new `doc_version`; the old chunks stay, so a snapshot's `policy_kb_as_of` still finds what was known then.

```sql
CREATE TABLE vectors.policy_chunks (
  chunk_id         text PRIMARY KEY,          -- <doc_id>@v<doc_version>#<n>
  watch_id         text        NOT NULL,
  doc_id           text        NOT NULL,      -- one official document
  doc_version      int         NOT NULL,
  doc_uri          text        NOT NULL,      -- gs://psi-<env>-docs/policy/<watch_id>/<doc_id>/v<doc_version>.<ext>
  source_name      text        NOT NULL,      -- ministry release, official portal, Hansard, Bernama
  source_url       text        NOT NULL,
  section_ref      text        NOT NULL,      -- clause or section as printed
  effective_date   date,
  lang             text        NOT NULL,
  text             text        NOT NULL,
  token_count      int         NOT NULL,      -- corpus total decides whole-text (< 50,000 tokens) or retrieval
  fts_tokens       text,
  fts              tsvector    GENERATED ALWAYS AS
                     (to_tsvector('simple'::regconfig, coalesce(fts_tokens, text))) STORED,
  embedding        vector(1024) NOT NULL,
  embedding_model  text        NOT NULL,
  recorded_at      timestamptz NOT NULL DEFAULT now(),  -- compared with snapshots.policy_kb_as_of
  superseded_at    timestamptz,                         -- set once, when a newer doc_version arrives
  UNIQUE (doc_id, doc_version, section_ref, embedding_model)
);
CREATE INDEX policy_chunks_hnsw ON vectors.policy_chunks
  USING hnsw (embedding vector_cosine_ops) WITH (m = 16, ef_construction = 64);
CREATE INDEX policy_chunks_fts  ON vectors.policy_chunks USING gin (fts);
CREATE INDEX policy_chunks_scope ON vectors.policy_chunks (watch_id, recorded_at);
```

### `vectors.report_sections`

Approved reports only, one row per template section, for writer and critic grounding through `search_reports`.

```sql
CREATE TABLE vectors.report_sections (
  report_id        text        NOT NULL,
  version_no       int         NOT NULL,      -- the approved version
  section_key      text        NOT NULL,      -- template section, e.g. summary, drivers
  watch_id         text        NOT NULL,
  period_start     timestamp   NOT NULL,
  period_end       timestamp   NOT NULL,
  text             text        NOT NULL,
  fts_tokens       text,
  fts              tsvector    GENERATED ALWAYS AS
                     (to_tsvector('simple'::regconfig, coalesce(fts_tokens, text))) STORED,
  embedding        vector(1024) NOT NULL,
  embedding_model  text        NOT NULL,
  PRIMARY KEY (report_id, version_no, section_key, embedding_model)
);
CREATE INDEX report_sections_hnsw ON vectors.report_sections
  USING hnsw (embedding vector_cosine_ops) WITH (m = 16, ef_construction = 64);
CREATE INDEX report_sections_fts  ON vectors.report_sections USING gin (fts);
```

### `vectors.gold_examples`

Few-shot candidates for the classifier: the 30 nearest to each request come from this table. It can hold only few-shot pool items, by construction: the composite foreign key points at `(gold_item_id, split)` and `split` must be `pool`, so a held-out item cannot be inserted.

```sql
CREATE TABLE vectors.gold_examples (
  gold_item_id      text        NOT NULL,
  split             text        NOT NULL CHECK (split = 'pool'),
  watch_id          text        NOT NULL,
  lang              text        NOT NULL,
  aspects           text[]      NOT NULL DEFAULT '{}',
  example_text      text        NOT NULL,  -- comment with its parent headline, as placed in a packet
  label             jsonb       NOT NULL,  -- adjudicated label in canonical values; encoded to codes per packet
  guideline_version text        NOT NULL,
  fts_tokens        text,
  fts               tsvector    GENERATED ALWAYS AS
                      (to_tsvector('simple'::regconfig, coalesce(fts_tokens, example_text))) STORED,
  embedding         vector(1024) NOT NULL,
  embedding_model   text        NOT NULL,
  PRIMARY KEY (gold_item_id, embedding_model),
  FOREIGN KEY (gold_item_id, split) REFERENCES gold.gold_items (gold_item_id, split)
);
CREATE INDEX gold_examples_hnsw ON vectors.gold_examples
  USING hnsw (embedding vector_cosine_ops) WITH (m = 16, ef_construction = 64);
CREATE INDEX gold_examples_fts  ON vectors.gold_examples USING gin (fts);
```

### `policy.policy_events`

The dated timeline that spikes and drivers are tied to ([FR-7](01-prd.md#fr-7-keep-policy-facts-and-a-dated-event-timeline)). Rows are never edited: a correction is a new row that supersedes the old, so an `event_id` cited in an approved report always resolves.

```sql
CREATE TABLE policy.policy_events (
  event_id             text PRIMARY KEY,
  watch_id             text        NOT NULL,
  event_date           date        NOT NULL,  -- MYT date it happened or was announced
  effective_date       date,                  -- when the change takes effect, if different
  kind                 text        NOT NULL CHECK (kind IN
                         ('announcement', 'price_change', 'eligibility_change', 'allowance_change',
                          'rollout', 'clarification', 'other')),
  title                text        NOT NULL,
  description          text        NOT NULL,
  source_name          text        NOT NULL,
  source_url           text        NOT NULL,  -- every event cites an official source
  chunk_id             text REFERENCES vectors.policy_chunks (chunk_id),  -- clause it rests on, if any
  recorded_at          timestamptz NOT NULL DEFAULT now(),  -- compared with snapshots.policy_kb_as_of
  recorded_by          text        NOT NULL,  -- policy collector service account or admin principal
  supersedes_event_id  text REFERENCES policy.policy_events (event_id),
  superseded_at        timestamptz             -- set once, when a correcting row arrives
);
CREATE INDEX policy_events_lookup ON policy.policy_events (watch_id, event_date);
```

`get_events(watch, from, to)` returns rows with `recorded_at <= policy_kb_as_of` and not superseded at that time.

### `reports.reports` and `reports.report_versions`

One `reports` row per run; every draft, fix, edit and approval is a `report_versions` row. A version row never changes after insert, except that its approval columns are set once. A trigger enforces both rules, and earlier approved versions stay when a post-approval correction adds a new one.

```sql
CREATE TABLE reports.reports (
  report_id             text PRIMARY KEY,           -- rep-<watch_id>-<w|m><yyyymmdd>
  run_id                text        NOT NULL UNIQUE,
  snapshot_id           text        NOT NULL,
  watch_id              text        NOT NULL,
  period_start          timestamp   NOT NULL,
  period_end            timestamp   NOT NULL,
  status                text        NOT NULL CHECK (status IN
                          ('drafting', 'checking', 'editor_review', 'approved')),
  findings_pack_uri     text,        -- gs://psi-<env>-docs/reports/<watch_id>/<run_id>/findings-pack.json
  findings_pack_sha256  text,
  current_version_no    int,
  approved_version_no   int,         -- newest approved version
  pdf_uri               text,        -- released PDF of the approved version
  pdf_sha256            text,
  released_at           timestamptz,
  created_at            timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE reports.report_versions (
  report_id          text        NOT NULL REFERENCES reports.reports (report_id),
  version_no         int         NOT NULL,     -- 1, 2, 3 ... in order of creation
  cycle              int         NOT NULL,     -- 1 + editor send-backs before this version
  critic_round       int CHECK (critic_round BETWEEN 0 AND 2),  -- 0 first draft, 1-2 fixes; NULL for editor edits
  author_kind        text        NOT NULL CHECK (author_kind IN ('writer', 'editor')),
  created_by         text        NOT NULL,     -- writer service account or editor SSO principal
  prompt_version     text,                     -- writer prompt version, for writer versions
  model_version      text,                     -- exact writer model version, for writer versions
  renderer_version   text        NOT NULL,     -- renderer library version that resolves the placeholders
  body               jsonb       NOT NULL,     -- the whole draft document: ids, versions, sections of blocks with placeholders and refs
  headlines          jsonb       NOT NULL CHECK (jsonb_typeof(headlines) = 'array'
                                                 AND jsonb_array_length(headlines) = 8),
  critic_result      jsonb,                    -- the critic result document: verdict, checks, fixes by reference
  editor_notes       text,                     -- send-back or edit notes
  edit_class         text CHECK (edit_class IN ('minor', 'substantive')),  -- minor = wording only
  approved_by        text,                     -- editor SSO principal
  approved_at        timestamptz,
  approved_headline  text,                     -- the chosen or edited headline
  created_at         timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (report_id, version_no),
  CHECK ((approved_at IS NULL) = (approved_by IS NULL))
);
```

`body` holds the whole draft document, as the schema in [Writer](agents/writer.md#the-draft-document) defines it, and `headlines` repeats its headlines for the approval columns; and `critic_result` the critic result schema in [Critic](agents/critic.md#check_draft). A number or quote appears in `body` only as a placeholder such as `{{F012}}` or `{{Q03}}`, listed in the block's references, so the critic recomputes a number from its figure and finds a quote by its `mention_id` without parsing prose. An editor version is stored in the same shape: the console turns the editor's edits back into placeholders where a figure or quote is kept, and a changed figure or quote is checked again ([Critic](agents/critic.md)). `edit_class` is the evidence for the Phase 2 gate, where a minor edit changes wording only ([Roadmap](roadmap.md#phase-2-full-system)).

### `ops.watches` and `ops.watch_memory`

`ops.watches` is the only mutable table that a run depends on. It holds current state, and every change to it is also written to the audit log.

```sql
CREATE TABLE ops.watches (
  watch_id               text PRIMARY KEY CHECK (watch_id ~ '^[a-z][a-z0-9_]*$'),
  state                  text        NOT NULL CHECK (state IN ('draft', 'active', 'paused', 'retired')),
  drift_hold             boolean     NOT NULL DEFAULT false,  -- a flag, not a state
  active_config_version  int,                     -- in force; NULL until the first approval
  draft_config           jsonb,                   -- pending draft, schema-validated, awaiting the editor
  draft_source           text CHECK (draft_source IN ('watch_builder', 'admin')),
  memory_version         int         NOT NULL DEFAULT 0,  -- bumped on every watch memory change
  updated_at             timestamptz NOT NULL,
  updated_by             text        NOT NULL
);
-- A trigger rejects any change to a row whose state is 'retired'.

CREATE TABLE ops.watch_memory (
  entry_id            bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  watch_id            text        NOT NULL REFERENCES ops.watches (watch_id),
  kind                text        NOT NULL CHECK (kind IN ('decision', 'standing_correction')),
  body                text        NOT NULL,  -- the editor's instruction; no author_hash, handle or quote
  source_report_id    text,
  source_version_no   int,
  added_in_version    int         NOT NULL,  -- watches.memory_version when added
  retired_in_version  int,                   -- set once, when the editor withdraws it
  created_by          text        NOT NULL,
  created_at          timestamptz NOT NULL DEFAULT now()
);
```

A packet built for a snapshot reads the entries with `added_in_version <= watch_memory_version` and not retired by then.

### `ops.audit_log`

Every MCP call, model call, report version, approval, watch change, drift hold and report view or download, with its `run_id`. It records ids and parameters only, never comment text ([FR-19](01-prd.md#fr-19-keep-an-audit-log)).

```sql
CREATE TABLE ops.audit_log (
  audit_id       bigserial,
  event_at       timestamptz NOT NULL DEFAULT now(),
  run_id         text,          -- report run_id or daily execution id; NULL only outside any run
  watch_id       text,
  actor_kind     text        NOT NULL CHECK (actor_kind IN ('agent', 'service', 'person')),
  actor          text        NOT NULL,  -- service account, or SSO principal of staff or a named client recipient
  action         text        NOT NULL,  -- e.g. mcp.call, model.call, report.version, report.approve,
                                        -- report.view, watch.approve, drift.hold
  target         text        NOT NULL,  -- tool name, model version, report_id or watch_id
  params         jsonb       NOT NULL DEFAULT '{}',  -- ids and parameters; free text as SHA-256 and length
  result         text        NOT NULL CHECK (result IN ('ok', 'denied', 'error')),
  rows_returned  int,
  tokens_in      int,
  tokens_out     int,
  latency_ms     int,
  PRIMARY KEY (audit_id, event_at),
  CHECK (NOT (params ?| ARRAY['text', 'quote', 'comment', 'author_signals', 'handle', 'display_name']))
) PARTITION BY RANGE (event_at);   -- monthly partitions

REVOKE UPDATE, DELETE, TRUNCATE ON ops.audit_log FROM PUBLIC;
```

A query string sent to `search_mentions` is free text written by an agent, and it may echo a comment, so it is logged as its SHA-256 and length. The `CHECK` blocks forbidden top-level keys; the shared logging library rejects them at any depth. Writers hold `INSERT` only; old months are removed by dropping partitions under the retention period.

### Control and evaluation tables

Some Postgres tables belong to one component and are specified beside it. None holds comment text, a handle or an `author_hash`.

| Table | Holds | Written by | Specified in |
| --- | --- | --- | --- |
| `ops.run_control`, `ops.a2a_tasks`, `ops.batch_queue`, `ops.escalations` | Live run state, one row per A2A dispatch, the batch submission queue, and escalations to people | Orchestrator; `drift-check` also raises escalations | [Orchestrator](agents/orchestrator.md#run-records) |
| `ops.classifier_releases` | One row per watch and classifier version, with its state (`candidate`, `promoting`, `current`, `retired`, `rejected`) and gate languages | Release pipeline; the orchestrator moves `promoting` to `current` | [Classifier](agents/classifier.md#bundles-and-versions) |
| `ops.release_gates` | A summary of each passing gate record: version pair, verdicts, `gate_langs`, `drift_reference`, signers | Gate scoring job, one way from staging | [Evaluation plan](07-evaluation-plan.md#gate-record) |
| `gold.drift_samples` | Each week's 100 drawn mentions per watch, their item text, and the annotator's and adjudicated labels | `drift-check` (draw); labelling queue (labels) | [Evaluation plan](07-evaluation-plan.md#weekly-drift-check) |
| `gold.retrieval_queries`, `gold.retrieval_judgements` | The judged retrieval queries and their relevance judgements | Labelling queue | [Evaluation plan](07-evaluation-plan.md) |

### `gold.gold_items` and `gold.gold_labels`

The gold set: two independent annotators per item and an adjudicated label ([Evaluation plan](07-evaluation-plan.md)). An item's split is set once and never changes, so a held-out item can never become a few-shot example.

```sql
CREATE TABLE gold.gold_items (
  gold_item_id       text PRIMARY KEY,
  watch_id           text        NOT NULL,
  stratum            text        NOT NULL CHECK (stratum IN ('ms', 'en_manglish', 'zh', 'ta')),
  lang               text        NOT NULL,
  split              text        NOT NULL CHECK (split IN ('pool', 'heldout')),
  origin             text        NOT NULL CHECK (origin IN
                       ('launch', 'new_watch', 'editor_correction', 'low_confidence')),
  source_mention_id  text,                   -- mention it came from; NULL once that mention has expired
  parent_title       text,
  item_text          text        NOT NULL,   -- text as labelled, @handles already @user
  added_at           timestamptz NOT NULL DEFAULT now(),
  retired_at         timestamptz,            -- held-out items retired at the quarterly refresh
  UNIQUE (gold_item_id, split),
  CHECK (origin <> 'editor_correction' OR split = 'pool')  -- corrections join the pool only
);
-- A trigger rejects any UPDATE of split. A retired held-out item is never moved to the pool.

CREATE TABLE gold.gold_labels (
  gold_item_id       text        NOT NULL REFERENCES gold.gold_items (gold_item_id),
  role               text        NOT NULL CHECK (role IN ('annotator_1', 'annotator_2', 'adjudicated')),
  labeller_id        text,        -- pseudonymous staff or contractor id; NULL when auto-adjudicated
  auto_agreed        boolean     NOT NULL DEFAULT false,  -- adjudicated row copied because both annotators agreed on every field
  guideline_version  text        NOT NULL,
  sentiment_score    numeric(4,3) NOT NULL CHECK (sentiment_score BETWEEN -1 AND 1),  -- the anchor; for adjudicated rows, an anchor or the mean of two (e.g. -0.75)
  sentiment_label    text        NOT NULL CHECK (sentiment_label IN ('negative', 'neutral', 'positive')),  -- derived from the score by the shared thresholds
  aspects            jsonb       NOT NULL,  -- [{"aspect": "...", "sentiment_score": -0.5, "sentiment_label": "..."}]
  stance_policy      text        NOT NULL CHECK (stance_policy IN ('support', 'oppose', 'mixed', 'none')),
  stance_govt        text        NOT NULL CHECK (stance_govt   IN ('support', 'oppose', 'mixed', 'none')),
  emotion            text        NOT NULL CHECK (emotion IN
                       ('anger', 'worry', 'relief', 'approval', 'mockery', 'none')),
  sarcasm            boolean     NOT NULL,
  labelled_at        timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (gold_item_id, role)
);
```

The annotation tool shows an annotator neither the other annotator's row nor the model's label until both rows exist. The human ceiling is Krippendorff's alpha between the `annotator_1` and `annotator_2` rows, per language; the release gate scores the model against `adjudicated` rows of `heldout` items.

## Model input and output schemas

Every LLM output is validated against a JSON Schema before anything is written. The two schemas that carry data between stores are the classifier's output and the analyst's findings pack.

### Classifier: input items and short codes

Inside a request, each mention is one compact object: `{"i": 7, "l": "ms", "p": "facebook", "h": "<parent headline>", "t": "<text>"}`. The model never sees a `mention_id`; code maps `i` back through the request's mapping.

The model answers in short codes, which keeps output tokens low and leaves no free text in which an injected instruction could travel ([R-20](risk-register.md)).

| Field | Code key | Codes | Decoded into |
| --- | --- | --- | --- |
| Item | `i` | Integer 1–50, the number the mention had in the request | `item_index`, then `mention_id` |
| Sentiment | `s` | Integer −100 to 100 | `sentiment_score` = s / 100; `sentiment_label` derived in code: s < −20 negative, s > 20 positive, otherwise neutral |
| Aspects | `a` | List of `{"k": "a<n>", "s": <−100..100>}`; `a1`…`aN` follow the order of `aspects` in the watch config | `aspects` with each aspect's name, score and derived label |
| Stance on the policy | `sp` | `S` support, `O` oppose, `M` mixed, `N` none | `stance_policy` |
| Stance on the government | `sg` | `S`, `O`, `M`, `N` as above | `stance_govt` |
| Emotion | `e` | `an` anger, `wo` worry, `re` relief, `ap` approval, `mo` mockery, `no` none | `emotion` |
| Sarcasm | `x` | `1` or `0` | `sarcasm` |
| Confidence | `c` | Integer 0–100 | `confidence` = c / 100 |

For the `fuel_subsidy` watch, `a1`…`a6` are `price`, `allowance`, `eligibility`, `access`, `leakage`, `fiscal_savings`.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://psi.internal/schemas/classifier-output/1.json",
  "title": "Classifier output for one request",
  "type": "object",
  "additionalProperties": false,
  "required": ["r"],
  "properties": {
    "r": {
      "type": "array",
      "minItems": 1,
      "maxItems": 50,
      "items": {
        "type": "object",
        "additionalProperties": false,
        "required": ["i", "s", "a", "sp", "sg", "e", "x", "c"],
        "properties": {
          "i":  {"type": "integer", "minimum": 1, "maximum": 50},
          "s":  {"type": "integer", "minimum": -100, "maximum": 100},
          "a":  {
            "type": "array",
            "items": {
              "type": "object",
              "additionalProperties": false,
              "required": ["k", "s"],
              "properties": {
                "k": {"type": "string", "pattern": "^a[1-9][0-9]?$"},
                "s": {"type": "integer", "minimum": -100, "maximum": 100}
              }
            }
          },
          "sp": {"enum": ["S", "O", "M", "N"]},
          "sg": {"enum": ["S", "O", "M", "N"]},
          "e":  {"enum": ["an", "wo", "re", "ap", "mo", "no"]},
          "x":  {"enum": [0, 1]},
          "c":  {"type": "integer", "minimum": 0, "maximum": 100}
        }
      }
    }
  }
}
```

Checks in code after the schema, all of which must pass before the request is staged:

1. Exactly one record per input item: the set of `i` values equals the request's numbers, with no gaps or repeats (50 for a full request).
2. Every `k` is a code the watch's config version defines, and no code appears twice in one record.
3. Any failure rejects the whole request; nothing is written in part.

An illustrative record for an invented comment, "Bagus la tu, tunggu 3 jam kat pam" (sarcasm about pump queues):

```json
{"i": 7, "s": -70, "a": [{"k": "a4", "s": -80}], "sp": "O", "sg": "N", "e": "mo", "x": 1, "c": 82}
```

It decodes to `sentiment_score` −0.70 (`negative`), aspect `access` at −0.80, `stance_policy` `oppose`, `stance_govt` `none`, `emotion` `mockery`, `sarcasm` true and `confidence` 0.82.

### Findings pack

The findings pack is the writer's only data input. Every figure carries metric name, `metric_version`, parameters and `snapshot_id`. Every quote carries `mention_id`, platform, language and aspect. No object in it has an author field: `additionalProperties: false` at every level means `author_hash`, `author_signals`, `url` or a handle cannot be added.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://psi.internal/schemas/findings-pack/1.json",
  "title": "Findings pack",
  "type": "object",
  "additionalProperties": false,
  "required": ["schema_version", "run_id", "snapshot_id", "previous_snapshot_id", "watch_id",
               "period", "figures", "spikes", "drivers", "clusters", "quotes", "coverage"],
  "properties": {
    "schema_version": {"const": "1"},
    "run_id": {"type": "string", "pattern": "^r-[a-z][a-z0-9_]*-[wm][0-9]{8}$"},
    "snapshot_id": {"type": "string", "pattern": "^s-[a-z][a-z0-9_]*-[wm][0-9]{8}$"},
    "previous_snapshot_id": {"type": ["string", "null"]},
    "watch_id": {"type": "string"},
    "period": {
      "type": "object",
      "additionalProperties": false,
      "required": ["start", "end"],
      "properties": {
        "start": {"type": "string", "description": "MYT civil time, inclusive"},
        "end": {"type": "string", "description": "MYT civil time, exclusive"}
      }
    },
    "figures":  {"type": "array", "minItems": 1, "items": {"$ref": "#/$defs/figure"}},
    "spikes":   {"type": "array", "items": {"$ref": "#/$defs/spike"}},
    "drivers":  {"type": "array", "items": {"$ref": "#/$defs/driver"}},
    "clusters": {"type": "array", "items": {"$ref": "#/$defs/cluster"}},
    "quotes":   {"type": "array", "items": {"$ref": "#/$defs/quote"}},
    "open_questions": {"type": "array", "items": {"$ref": "#/$defs/open_question"}},
    "coverage": {"$ref": "#/$defs/coverage"}
  },
  "$defs": {
    "figure_id": {"type": "string", "pattern": "^F[0-9]{3}$"},
    "quote_id":  {"type": "string", "pattern": "^Q[0-9]{2}$"},
    "figure": {
      "type": "object",
      "additionalProperties": false,
      "required": ["figure_id", "metric", "metric_version", "params", "snapshot_id",
                   "field", "value", "unit", "low_volume"],
      "properties": {
        "figure_id": {"$ref": "#/$defs/figure_id"},
        "metric": {"enum": ["mention_count", "set_aside_share", "net_sentiment_weighted",
                            "net_sentiment_unweighted", "net_sentiment_range",
                            "sentiment_label_share", "aspect_share", "aspect_sentiment",
                            "platform_split", "language_split", "stance_distribution",
                            "emotion_distribution", "owned_reactions", "low_volume_flag",
                            "period_change", "sentiment_series", "spike_detection",
                            "theme_clusters", "coverage_summary"]},
        "metric_version": {"type": "string"},
        "params": {
          "type": "object",
          "additionalProperties": {"type": ["string", "number", "boolean", "null"]}
        },
        "snapshot_id": {"type": "string"},
        "field": {"type": "string", "description": "Path of this value inside the metric's result, e.g. value or platforms.facebook.count"},
        "value": {"type": ["number", "string", "null"]},
        "unit": {"enum": ["score", "share", "count", "difference", "z_score", "label"]},
        "low_volume": {"type": "boolean"}
      }
    },
    "spike": {
      "type": "object",
      "additionalProperties": false,
      "required": ["spike_id", "day", "series", "aspect", "figure_ids", "event_id", "news_mention_ids"],
      "properties": {
        "spike_id": {"type": "string"},
        "day": {"type": "string", "format": "date"},
        "series": {"enum": ["volume", "net_sentiment"]},
        "aspect": {"type": ["string", "null"]},
        "figure_ids": {"type": "array", "minItems": 1, "items": {"$ref": "#/$defs/figure_id"}},
        "event_id": {"type": ["string", "null"], "description": "policy_events.event_id, or null for no matched event"},
        "news_mention_ids": {"type": "array", "items": {"type": "string"}}
      }
    },
    "driver": {
      "type": "object",
      "additionalProperties": false,
      "required": ["driver_id", "aspect", "figure_ids", "event_id", "quote_ids", "note"],
      "properties": {
        "driver_id": {"type": "string"},
        "aspect": {"type": ["string", "null"]},
        "figure_ids": {"type": "array", "minItems": 1, "items": {"$ref": "#/$defs/figure_id"}},
        "event_id": {"type": ["string", "null"]},
        "quote_ids": {"type": "array", "items": {"$ref": "#/$defs/quote_id"}},
        "note": {"type": "string", "maxLength": 400}
      }
    },
    "cluster": {
      "type": "object",
      "additionalProperties": false,
      "required": ["cluster_id", "name", "figure_ids", "quote_ids"],
      "properties": {
        "cluster_id": {"type": "string"},
        "name": {"type": "string", "maxLength": 80},
        "figure_ids": {"type": "array", "minItems": 1, "items": {"$ref": "#/$defs/figure_id"}},
        "quote_ids": {"type": "array", "items": {"$ref": "#/$defs/quote_id"}}
      }
    },
    "open_question": {
      "type": "object",
      "additionalProperties": false,
      "required": ["question_id", "cut", "nearest_metric", "reason"],
      "properties": {
        "question_id":    {"type": "string", "pattern": "^OQ[0-9]{2}$"},
        "cut":            {"type": "object", "description": "The dimensions the missing figure would need, e.g. aspect and platform",
                           "additionalProperties": {"type": ["string", "null"]}},
        "nearest_metric": {"type": ["string", "null"]},
        "reason":         {"type": "string", "maxLength": 300}
      }
    },
    "quote": {
      "type": "object",
      "additionalProperties": false,
      "required": ["quote_id", "mention_id", "platform", "lang", "aspect", "text", "translation", "has_media"],
      "properties": {
        "quote_id": {"$ref": "#/$defs/quote_id"},
        "mention_id": {"type": "string"},
        "platform": {"enum": ["facebook", "instagram", "tiktok", "x", "youtube", "news", "other"]},
        "lang": {"type": "string"},
        "aspect": {"type": ["string", "null"]},
        "text": {"type": "string", "description": "Exactly as stored in psi.mentions.text"},
        "translation": {"type": ["string", "null"]},
        "has_media": {"type": "boolean", "description": "True flags the quote for the editor"}
      }
    },
    "coverage": {
      "type": "object",
      "additionalProperties": false,
      "required": ["figure_ids", "gaps", "changes"],
      "properties": {
        "figure_ids": {"type": "array", "minItems": 1, "items": {"$ref": "#/$defs/figure_id"}},
        "gaps": {
          "type": "array",
          "items": {
            "type": "object",
            "additionalProperties": false,
            "required": ["source", "day", "kind"],
            "properties": {
              "source": {"type": "string"},
              "day": {"type": "string", "format": "date"},
              "kind": {"enum": ["missing", "partial", "paused", "unlabelled"]}
            }
          }
        },
        "changes": {
          "type": "object",
          "additionalProperties": false,
          "required": ["watch_config_version", "previous_watch_config_version",
                       "model_version", "previous_model_version", "not_comparable_aspects"],
          "properties": {
            "watch_config_version": {"type": "integer"},
            "previous_watch_config_version": {"type": ["integer", "null"]},
            "model_version": {"type": "string"},
            "previous_model_version": {"type": ["string", "null"]},
            "not_comparable_aspects": {"type": "array", "items": {"type": "string"}}
          }
        }
      }
    }
  }
}
```

Checks in code after the schema:

1. Every figure's `snapshot_id` equals the pack's `snapshot_id`, and its `metric_version` is the one the pinned metric library assigns. `period_change` reads the previous snapshot itself.
2. Every `figure_id`, `quote_id`, `event_id` and `cluster_id` referenced anywhere exists.
3. Every quote's `mention_id` is a retained mention in the snapshot, and `text` equals the stored text after whitespace normalisation.
4. No more than two quotes come from one `author_hash`. The check looks the hashes up in the warehouse; the hashes never enter the pack.
5. Free-text fields (`note`, `name`) carry no figures; the critic fails any number in a draft that has no figure reference.

## Identity and privacy in the data

The data model holds no way back from a row to a person. Authors exist only as a salted hash, used for bot scoring and to spread evidence across accounts ([ADR 0009](adr/0009-aggregate-only-reporting.md)).

### Where `author_hash` lives

| Place | Holds `author_hash`? | Why |
| --- | --- | --- |
| Raw bucket payloads | Yes, in place of each account identifier | Lineage and replay |
| `psi.mentions` | Yes | Hygiene: duplicates by one author, near-identical text across authors |
| `vectors.mention_vectors` | Yes | The cap of two results per `author_hash` |
| `psi.classifications`, `psi.hygiene_flags`, `psi.daily_aggregates`, `psi.snapshots`, findings packs, reports, `ops.audit_log`, gold set | No | Nothing there needs it |

No metric groups, lists or filters by `author_hash`, and no tool accepts one as a parameter ([MCP tools](05-mcp-tools.md)). `burst_id` groups mentions, never accounts.

### What `author_signals` contain

| Field | Content | Basis |
| --- | --- | --- |
| `account_age_days` | Days from account creation to collection | Creation date in the payload |
| `follower_bucket` | One of `lt_100`, `100_999`, `1k_10k`, `10k_100k`, `100k_plus` | Follower count in the payload |
| `posts_per_day` | Lifetime posts divided by account age, one decimal place | Post count and creation date, where the platform supplies both |

Signals are computed at ingest and used only for bot scoring; only hygiene receives them from a tool. The raw payload keeps the platform's own exact fields; only the coarse signal leaves the raw bucket.

### What is never stored

- Handles, display names, profile URLs, platform user ids or avatars, anywhere, including the raw bucket. In-text `@handle` tokens become `@user`.
- Any table or file that maps an `author_hash` back to an account. The salt exists only in Secret Manager.
- Images or video. Payloads keep media links; `has_media` records that a link exists.
- Private messages or closed-group content; PSI reads public posts and comments only.
- Inferred traits of authors: no column holds age, gender, ethnicity, religion, location or political leaning of any person. Location fields in a payload stay in the raw bucket; the normaliser does not map them.
- Comment text in A2A messages, the audit log or application logs. Logs carry ids and hashes.

### Who can read what

Agents hold no credentials; they read only through their own MCP servers. The table lists the principals that touch stores directly. People reach data only through the editor console, by role ([FR-18](01-prd.md#fr-18-enforce-roles)).

| Principal (service account) | Raw bucket | BigQuery | Postgres schemas | Docs bucket |
| --- | --- | --- | --- | --- |
| Collectors (one per source; ingest) | Create objects; read the salt | None | None | None |
| Normaliser (ingest) | Read | Append `mentions` | Write `policy` | Write `policy/` |
| `warehouse` MCP server | None | Read `psi`; append `classifications` (classifier only), `hygiene_flags` (hygiene only), and `runs`, `snapshots`, `daily_aggregates` (orchestrator only); read and write `psi_staging` | Read `ops.classifier_releases` and `ops.release_gates`, to pin a snapshot | None |
| `retrieval` MCP server | None | None | Read `vectors` | None |
| `policy-kb` MCP server | None | Read `watch_configs` | Read `policy`, `vectors.policy_chunks`, `ops.watches`, `ops.watch_memory` | Read `policy/` |
| `reports` MCP server | None | None | Read and write `reports`; read `ops.watch_memory` | Read and write `reports/` |
| Embedding job | None | Read `mentions`, `classifications`, `hygiene_flags` | Read `policy`, approved `reports` sections and `gold` pool items; write `vectors` | None |
| Policy collector | Create objects | None | None | None |
| Editor console | None | Append `watch_configs`; everything else through MCP servers | Read and write `ops.watches` (including lifting a drift hold), `ops.watch_memory`, editor versions and approvals in `reports`, `gold` | Read `reports/`; write released PDFs |
| Orchestrator | None | None | Read and write its control tables (`ops.run_control`, `ops.a2a_tasks`, `ops.batch_queue`, `ops.escalations`) and the state of `ops.classifier_releases`; read `ops.watches`, write `ops.watches.draft_config` | None |
| `drift-check` job | None | Read `mentions`, `classifications`, `hygiene_flags` | Write `gold.drift_samples`, `ops.watches.drift_hold`, `ops.escalations`; read `ops.release_gates`, `ops.classifier_releases` | None |
| Release pipeline and gate scoring job | None | None | Write `ops.classifier_releases` (new versions) and `ops.release_gates` (one-way summaries from staging) | None |
| Every service above | None | None | Insert into `ops.audit_log` | None |

| Person (SSO role) | What they can read |
| --- | --- |
| Editor | Drafts, findings packs, aggregate metrics, and a quoted mention by `mention_id` (its text, labels and `author_hash`; never a name or handle) |
| Analyst | The same as the editor; cannot approve |
| Admin | Drafts, findings packs and aggregate metrics; watches, roles and the audit log; not quoted mentions |
| Annotators, senior adjudicator | Their own queue of gold items, through the annotation view |
| Platform engineer | Runs, snapshots, aggregates and logs. In prod, no standing read on the raw bucket or on mention text: access is a time-bound, logged grant for a named fault |

No role, and no principal, can search, list or filter mentions by author.

## Retention per store

Retention follows the Meltwater licence and each platform's terms; counsel sets the periods, and counsel's sign-off is a go-live gate ([R-08](risk-register.md), [R-14](risk-register.md)). This document fixes the mechanism, not the values.

| Store and tables | Holds comment text? | Retention | Mechanism |
| --- | --- | --- | --- |
| Raw bucket | Yes | No longer than the shortest applicable licence or platform term | Locked bucket retention policy; lifecycle delete at the same age |
| `psi.mentions`, `psi.classifications`, `psi.hygiene_flags` | Mentions: yes | Same period as the raw bucket, counted from the published day | `partition_expiration_days` |
| `psi_staging` | Yes | 30 days | Partition expiry |
| `vectors.mention_vectors` | Yes | Same period as `psi.mentions` | Drop monthly partitions |
| `psi.daily_aggregates`, `psi.runs`, `psi.snapshots`, `psi.watch_configs` | No | As long as the approved reports they support | Set by counsel |
| `reports` schema, `reports/` objects, `vectors.report_sections` | Quotes only | Set by counsel for the client's records; quotes stay within licence terms | Deletion job, audit-logged |
| `policy` schema, `vectors.policy_chunks`, `policy/` objects | No (official texts) | Life of the watch plus report retention | Deletion job |
| `gold` schema, `vectors.gold_examples` | Yes (labelled copies) | A named item in counsel's review, since gold items outlive their source mentions | Set by counsel |
| `ops.audit_log` | No | Set by counsel | Drop monthly partitions |
| Daily BigQuery table snapshots of `classifications`, `hygiene_flags`, `runs`, `snapshots`, `daily_aggregates`, `watch_configs` ([Deployment strategy](10-deployment-strategy.md#backup-and-recovery)) | No | Never longer than the source table's own retention | Snapshot expiration time set to match |
| Hash salt | Not applicable | Life of the environment | Secret Manager |

A retention check at each monthly review confirms no store holds data older than its period ([ADR 0001](adr/0001-licensed-and-official-data-only.md)). When mention rows expire, figures in older approved reports can no longer be recomputed; the report keeps its findings pack, and the fingerprint check says why.

## Lineage: from raw payload to an approved figure

Every figure in an approved report can be walked back to the raw lines it came from, through ids alone.

```mermaid
flowchart LR
    P["Source record"] --> RO["Raw object: batch_id"]
    RO --> M["mentions: mention_id, raw_uri, raw_line"]
    M --> H["hygiene_flags: hygiene_version"]
    M --> C["classifications: model_version, request_id"]
    M --> S["snapshots: snapshot_id"]
    H --> S
    C --> S
    S --> F["Findings pack figure: figure_id, metric_version"]
    S --> Q["Findings pack quote: quote_id, mention_id"]
    F --> V["report_versions body: figure_refs"]
    Q --> V
    V --> A["Approved version: report_id, version_no"]
```

Notice that the snapshot is the only route from stored rows to the findings pack: no figure or quote reaches a draft without passing through `snapshot_id`.

| Step | Writes | Ids that link it forward |
| --- | --- | --- |
| 1. Collect | Raw object, account identifiers replaced | `batch_id`, object path; audit row with the daily execution id |
| 2. Normalise | `psi.mentions` row | `mention_id`, `raw_uri`, `raw_line`, `row_sha256`, `normaliser_version` |
| 3. Hygiene | `psi.hygiene_flags` row | `mention_id`, `hygiene_version`, `run_id` |
| 4. Embed | `vectors.mention_vectors` row | `mention_id`, `embedding_model` |
| 5. Label | Staged result, then `psi.classifications` row | `mention_id`, `model_version`, `prompt_version`, `job_id`, `request_id`, `item_index` |
| 6. Freeze and seal | `psi.runs` rows, `psi.snapshots` row, `psi.daily_aggregates` rows | `run_id`, `snapshot_id`, every pin |
| 7. Analyse | Findings pack in `psi-<env>-docs`, referenced from `reports.reports` | `figure_id` with metric, `metric_version`, params, `snapshot_id`; `quote_id` with `mention_id` |
| 8. Draft and check | `reports.report_versions` rows | `figure_refs`, `quote_refs`, `critic_result` |
| 9. Approve and release | Approval columns on the version; PDF | `report_id`, `version_no`, `snapshot_id`; audit rows for approval, views and downloads |

Tracing a number back takes five lookups: the PDF's version row gives the `figure_ref`; the findings pack gives metric, `metric_version`, parameters and `snapshot_id`; `get_snapshot(run_id)` gives the pins; the metric re-runs over `psi.mentions_as_of` and returns the same value; each contributing row's `raw_uri` and `raw_line` open the licensed payload.

## Related documents

- [PRD](01-prd.md): FR-6, FR-11, FR-12, FR-16, FR-18, FR-19 and NFR-3, which these schemas serve
- [System design](02-system-design.md): the daily pipeline, the report-day run and the named metrics that read these tables
- [Architecture](03-architecture.md): where each store sits in the four layers
- [MCP tools](05-mcp-tools.md): the tools that read and write these tables, including `run_metric`, `get_snapshot`, `write_classifications` and `write_hygiene`
- [RAG and context](06-rag-and-context.md): passage formats, hybrid retrieval and context packets over the `vectors` schema
- [Evaluation plan](07-evaluation-plan.md) and [Annotation guidelines](08-annotation-guidelines.md): how the `gold` schema is filled and scored
- [Deployment strategy](10-deployment-strategy.md): Terraform, projects and service accounts
- [Security and threat model](11-security-and-threat-model.md): roles, perimeter and red lines
- [SLOs and observability](12-slos-and-observability.md): the audit log and run tracing
- Agents: [orchestrator](agents/orchestrator.md), [hygiene](agents/hygiene.md), [classifier](agents/classifier.md), [analyst](agents/analyst.md), [critic](agents/critic.md)
- ADRs: [0001](adr/0001-licensed-and-official-data-only.md), [0004](adr/0004-self-hosted-embeddings-and-reranker.md), [0005](adr/0005-rag-never-counts.md), [0008](adr/0008-batch-labelling-50-per-request.md), [0009](adr/0009-aggregate-only-reporting.md)
- Runbooks: [Report day](runbooks/report-day.md), [Batch job failure](runbooks/batch-job-failure.md), [Model rollback](runbooks/model-rollback.md)
- [Glossary](glossary.md), [Risk register](risk-register.md), [Roadmap](roadmap.md)

## Sources

- [Vertex AI batch for Claude](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/partner-models/claude/batch)
- [multilingual-e5-large](https://huggingface.co/intfloat/multilingual-e5-large)
