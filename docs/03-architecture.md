# Architecture

*Status: Development in progress · Not yet deployed · Deployment plan complete · Last updated: December 2026*

PSI is built in four layers that each talk only to the next: plain-code collectors fill a context layer of five stores, MCP servers are the only way into those stores, and seven agent services work on top over A2A. Work runs on two rhythms: a daily rhythm that collects, scores, embeds and labels, and a report day on which the report crew drafts a checked briefing for the editor. Three structural rules hold everywhere: agents reach data only through MCP, agents talk to each other only over A2A, and collectors are code, not agents. Behaviour, metrics and failure handling are in [System design](02-system-design.md); schemas are in [Data model](04-data-model.md).

## Contents

- [Layers, rhythms and structural rules](#layers-rhythms-and-structural-rules)
- [System context](#system-context)
- [Containers](#containers)
- [Agent layer components](#agent-layer-components)
- [Deployment view](#deployment-view)
- [Trust boundaries](#trust-boundaries)
- [Interaction sequences](#interaction-sequences)
- [Interface conventions](#interface-conventions)
- [Portability: the AWS Malaysia fallback](#portability-the-aws-malaysia-fallback)
- [Related documents](#related-documents)
- [Sources](#sources)

## Layers, rhythms and structural rules

Each layer has one job and one neighbour on each side, so a part can be replaced without touching the layers it does not border.

```mermaid
flowchart TB
    subgraph AG["Agent layer (A2A)"]
        ORC["Orchestrator"]
        SPEC["Watch builder, hygiene, classifier,<br/>analyst, writer, critic"]
    end
    subgraph TO["Tool layer (MCP)"]
        MCPS["warehouse, retrieval, policy-kb, reports<br/>Meltwater MCP through the relay"]
    end
    subgraph CO["Context layer"]
        ST["Raw bucket, warehouse, vector store,<br/>policy KB, report store"]
    end
    subgraph DA["Data layer"]
        COLL["Collectors, normaliser, embedding job"]
    end
    SRC["Licensed and official sources"] --> COLL
    COLL -- writes --> ST
    MCPS -- reads and owned writes --> ST
    ORC -- A2A tasks --> SPEC
    SPEC -- MCP tool calls --> MCPS
    ORC -- MCP tool calls --> MCPS
    SPEC -- model calls --> VAI["Vertex AI: Claude"]
```

Notice that no arrow runs from an agent to a store: every path from the agent layer to mention, label and report data passes through an MCP server. The two bounded exceptions in [Structural rules](#structural-rules), the orchestrator's `ops` control tables and the classifier's `psi_staging` dataset, hold no such data.

| Layer | Parts | Job |
| --- | --- | --- |
| Data | Collectors (one Cloud Run job per source), normaliser, embedding job | Pull licensed and official data, hash authors at ingest, land raw payloads, map them to the mention schema, compute embeddings |
| Context | Raw bucket, warehouse, vector store, policy knowledge base, report store | Hold every payload, mention, label, vector, policy fact and report version, in asia-southeast1 |
| Tool | Four in-house MCP servers (`warehouse`, `retrieval`, `policy-kb`, `reports`) and Meltwater's remote MCP server, reached through a relay; `retrieval-models`, an internal model service that only the retrieval server calls | The only interface agents have to data; every call logged with its `run_id` |
| Agent | Orchestrator plus six specialist agent services, each a Cloud Run service with a signed agent card | Turn data into a checked draft for the editor |

### Two rhythms

Most work happens daily, so report day finalises a week of work rather than starting it.

| Rhythm | Trigger | What runs | Agents involved |
| --- | --- | --- | --- |
| Daily | Cloud Scheduler starts one `daily-cycle` execution per active watch at 00:30 MYT; owned-account pulls run on their own schedule every 6 hours (00:00, 06:00, 12:00, 18:00 MYT) | Collectors, normaliser (authors hashed before any write), hygiene daily pass, embedding job, one Vertex AI batch labelling job per watch | Orchestrator, hygiene, classifier |
| Report day | Cloud Scheduler at 07:00 MYT every day; the orchestrator opens runs only for watches due that day (Monday for weekly watches, the first working day of the month for monthly ones) | Snapshot, completeness check, catch-up labelling, period-wide hygiene pass, analyst, writer, critic, editor | Orchestrator, hygiene, classifier, analyst, writer, critic |
| On demand | An admin opens a draft watch in the editor console | Watch builder drafts the watch for the editor | Orchestrator, watch builder |

### Structural rules

| Rule | How the structure enforces it |
| --- | --- |
| Agents reach data only through MCP | Agent service accounts hold no role on BigQuery, Cloud SQL or the context-layer buckets; only MCP servers and data-layer jobs do. Two bounded exceptions, neither touching mention, label or report data: the classifier writes request rows to, and reads result rows from, the `psi_staging` BigQuery dataset that its Vertex AI batch jobs read and write, and labels reach the classification table only through `write_classifications`; the orchestrator, which has no model, reads and writes its own control tables in the `ops` schema (run, task, queue and escalation records, classifier release states, watch-builder drafts) and reads `ops.watches` (see [Stores and who writes them](#stores-and-who-writes-them)). |
| Agents talk to each other only over A2A, and only the orchestrator sends tasks | The orchestrator is the only A2A client of the six specialists; specialists serve skills and never hand tasks to each other. The editor console's only A2A calls are to the orchestrator's own two skills, `start_run` and `run_status`. |
| Collectors are code, not agents | Collectors, the normaliser, the embedding job and `drift-check` are Cloud Run jobs with no Vertex AI role, so they cannot call a model. |
| Agents hold no credentials | Platform tokens, the Meltwater token and the author-hash salt live in Secret Manager, readable only by the collectors, the ingest service and the Meltwater relay. Agents authenticate with their own service account identity. |
| No LLM in workflow control or bot scoring | The orchestrator and hygiene have no Vertex AI role ([ADR 0007](adr/0007-deterministic-orchestrator-and-hygiene.md)). |
| References, not data, between services | A2A messages and artifacts carry ids and versions (`run_id`, `snapshot_id`, table version, draft version), never comment text. |
| Every call carries a `run_id` | MCP servers reject a call without one. A daily execution carries an id derived from `watch_id` and the MYT date in the `run_id` field, and a watch draft gets its own `run_id`, so the rule has no exception (see [Interface conventions](#interface-conventions)). |
| People enter only through the editor console | The console is the only service reachable by people, behind Identity-Aware Proxy and SSO. |

Phase 1 runs all agents in one process behind these same A2A and MCP interfaces; the container view below is the Phase 2 shape, and the streaming ingest service arrives in Phase 3 ([Roadmap](roadmap.md)).

## System context

PSI reads from five kinds of external source, calls one model host, and serves people only through the editor console; it never writes to any platform.

```mermaid
flowchart LR
    subgraph PPL["People"]
        POL["Client policy team"]
        MED["Client media team"]
        STAFF["Editor, analysts, admins"]
        ANN["Annotators and adjudicator"]
    end
    subgraph MW["Meltwater"]
        MWAPI["Meltwater API"]
        MWSTR["Meltwater streaming"]
        MWMCP["Meltwater MCP server"]
    end
    subgraph PLAT["Platform APIs"]
        META["Meta Graph API"]
        YT["YouTube Data API"]
        XAPI["X API"]
    end
    OFF["Official policy sources"]
    PSI["Policy Sentiment Intelligence"]
    VAI["Vertex AI: Claude"]

    MWAPI -- daily exports --> PSI
    MWSTR -- webhook, Phase 3 --> PSI
    PSI -- tool calls --> MWMCP
    META -- owned comments --> PSI
    YT -- owned and public comments --> PSI
    XAPI -- owned reads and extra depth --> PSI
    OFF -- policy texts and changes --> PSI
    PSI -- model calls --> VAI
    STAFF -- review and approve --> PSI
    ANN -- labels --> PSI
    PSI -- approved PDF link --> POL
    MED -. tags own posts .-> META
```

Notice that the client's media team touches PSI only indirectly, by tagging posts on the platforms, and the policy team receives only approved reports.

| External system | What flows | Direction | Protocol | Authentication |
| --- | --- | --- | --- | --- |
| Meltwater API | Recurring export of each watch's saved search (one saved search per watch); creation of the recurring export when a watch becomes active | In (export pulls); out (export set-up) | HTTPS API, export rather than search for large pulls ([Meltwater listening overview][mw-listen]) | Meltwater token in Secret Manager, read by `collect-meltwater` |
| Meltwater streaming (Phase 3) | Mentions as they arrive, used only for spike alerts | In (push) | HTTPS webhook into `ingest-webhook` | Per-request verification, set in [Security and threat model](11-security-and-threat-model.md) |
| Meltwater MCP server | Saved searches, Boolean query help, mention search, analytics | Out (tool calls) and back | MCP over HTTPS, remote server | OAuth or API token in the `apikey` header ([Meltwater MCP guide][mw-mcp]); the token is held by the Meltwater relay only |
| Meta Graph API | Comments and reactions on the client's posts, reaction breakdown, insights | In (pull every 6 hours) | HTTPS API | Platform token in Secret Manager, read by `collect-owned` |
| YouTube Data API | Comments on the client's videos (every 6 hours); comments on news channels' videos about the policy (daily) | In (pull) | HTTPS API | Credentials in Secret Manager, read by `collect-owned` and `collect-youtube` |
| X API | Owned reads (every 6 hours); X API Enterprise for extra depth where Meltwater's X coverage is thin (daily) | In (pull) | HTTPS API | Tokens in Secret Manager, read by `collect-owned` and `collect-x` |
| Official policy sources | Policy text and dated changes from ministry releases, the programme's official portal, Hansard and Bernama | In (pull, on change) | HTTPS | Public, none |
| Vertex AI | Claude model calls (online) and Claude batch jobs reading and writing BigQuery ([Vertex AI batch for Claude][vertex-batch]) | Out and back, inside the VPC Service Controls perimeter | Vertex AI API | Each agent's own service account (IAM) |
| Editor, analysts, admins | Drafts, critic notes, findings, aggregate metrics, quoted mentions by `mention_id`; approvals, edits, send-backs, watch changes | Both | HTTPS to the editor console | Identity-Aware Proxy and SSO; role checked on the server ([PRD FR-18](01-prd.md#fr-18-enforce-roles)) |
| Annotators and senior adjudicator | Gold-set items, the weekly drift-check sample; labels and adjudications | Both | HTTPS to the editor console's labelling queue | Identity-Aware Proxy and SSO; their sign-in opens only the labelling queue, which shows item text and parent headline, never `author_hash` |
| Client policy team | The approved report as a PDF | Out | Sign-in-required link from the editor console, expiring after 30 days; every view and download logged | Identity-Aware Proxy; named recipients only |
| Client media team | Tags on the client's own posts (for example `tag:fuel_subsidy`) | None directly; read through the owned-account collector | Not applicable | Not applicable |

## Containers

PSI deploys as 15 Cloud Run services (14 from Phase 2, plus the streaming ingest service in Phase 3), eight Cloud Run jobs, four Cloud Workflows workflows and four Cloud Scheduler jobs, over three managed stores. Every service and job has its own service account.

```mermaid
flowchart TB
    PPL["People: editor, analysts, admins,<br/>annotators, client recipients"]
    subgraph FRONT["Front door"]
        IAP["Identity-Aware Proxy and SSO"]
        CON["editor-console"]
    end
    subgraph CTRL["Control"]
        SCH["Cloud Scheduler"]
        WF["Cloud Workflows"]
        ORC["orchestrator"]
    end
    subgraph AGT["Agent services"]
        WB["watch-builder"]
        HY["hygiene"]
        CL["classifier"]
        AN["analyst"]
        WR["writer"]
        CR["critic"]
    end
    subgraph MCPL["MCP servers"]
        MWH["mcp-warehouse"]
        MRT["mcp-retrieval"]
        MPK["mcp-policy-kb"]
        MRP["mcp-reports"]
        REL["meltwater-relay"]
        RMOD["retrieval-models"]
    end
    subgraph JOBS["Cloud Run jobs"]
        COLJ["collect-* (five jobs)"]
        NRM["normaliser"]
        EMB["embed"]
        DRF["drift-check"]
    end
    subgraph STORES["Stores"]
        GCS["Cloud Storage:<br/>raw, docs"]
        BQ["BigQuery: warehouse,<br/>label staging"]
        PG["Cloud SQL Postgres<br/>with pgvector"]
    end
    ING["ingest-webhook (Phase 3)"]
    SM["Secret Manager"]
    VAI["Vertex AI: Claude, batch"]
    EXT["External APIs and<br/>Meltwater MCP"]

    PPL --> IAP --> CON
    CON -- A2A --> ORC
    CON -- MCP reads --> MWH & MRP
    SCH --> WF
    SCH --> DRF
    WF -- step calls --> ORC
    WF -- runs --> JOBS
    ORC -- A2A --> AGT
    AGT -- MCP --> MCPL
    AGT -- model calls --> VAI
    MWH --> BQ
    MWH --> PG
    MRT --> PG
    MRT --> RMOD
    MPK --> PG
    MRP --> PG
    MRP --> GCS
    REL --> EXT
    COLJ --> EXT
    COLJ --> GCS
    ING --> GCS
    NRM --> BQ
    NRM --> PG
    EMB --> PG
    SM -.-> COLJ & REL
```

Notice that Cloud Workflows drives both the jobs and the orchestrator, while only the orchestrator sends A2A tasks to the agents.

### Cloud Run services

| Unit | Type | Responsibility | Talks to |
| --- | --- | --- | --- |
| `orchestrator` | Cloud Run service, deterministic Python, no LLM; A2A server with skills `start_run` and `run_status`; A2A client of the six specialists | Opens runs, freezes and seals snapshots, dispatches A2A tasks, tracks them, retries, escalates to the editor; keeps the registry of approved signed cards and the per-project batch submission queue (at most 4 concurrent jobs) | Cloud Workflows (receives step calls, sends callbacks); specialists (A2A); `mcp-warehouse`, `mcp-reports` (MCP); operations tables in Cloud SQL |
| `watch-builder` | Cloud Run service, Python with ADK, Claude Opus 5.5 | Turns a new policy into a draft watch: keywords in four languages, aspects, Meltwater Boolean query (Phase 2) | `mcp-policy-kb`, `meltwater-relay`; Vertex AI |
| `hygiene` | Cloud Run service, Python rules and statistics, no LLM | Scores bots, spam, duplicates and coordinated bursts; daily on new mentions, period-wide on report day | `mcp-warehouse`, `mcp-policy-kb` |
| `classifier` | Cloud Run service, Python with ADK, Claude Haiku 5.5 | Labels sentiment, aspects, stance, emotion and sarcasm, 50 mentions per request; one Vertex AI batch job per watch per day, standard API for report-day catch-up | `mcp-warehouse`, `mcp-retrieval`, `mcp-policy-kb`; Vertex AI; `psi_staging` dataset |
| `analyst` | Cloud Run service, Python with ADK, Claude Opus 5.5 (Claude Haiku 5.5 names clusters) | Runs named metrics, ties spikes to events, clusters themes, picks quotes; saves the findings pack | `mcp-warehouse`, `mcp-retrieval`, `mcp-policy-kb`, `mcp-reports`, `meltwater-relay`; Vertex AI |
| `writer` | Cloud Run service, Python with ADK, Claude Opus 5.5 | Drafts the briefing and eight headline variants from the findings pack | `mcp-reports`, `mcp-retrieval`, `mcp-policy-kb`; Vertex AI |
| `critic` | Cloud Run service, Python with ADK, Claude Sonnet 5.5 | Checks every number, claim, quote and identifiability; returns pass or notes (Phase 2) | `mcp-warehouse`, `mcp-retrieval`, `mcp-policy-kb`, `mcp-reports`; Vertex AI |
| `mcp-warehouse` | Cloud Run service, MCP server | Named metrics, mention reads, snapshots, owned writes for classifications and hygiene scores | BigQuery; Cloud SQL (`ops.classifier_releases`, `ops.release_gates`, read-only, to pin a snapshot) |
| `mcp-retrieval` | Cloud Run service, MCP server | Metadata filter, hybrid full-text and vector search, reranking, author spread; few-shot examples for the classifier | Cloud SQL (vector store); `retrieval-models` |
| `retrieval-models` | Cloud Run service, internal, scales to zero; model weights baked into the image and pinned by checksum | Query embedding with multilingual-e5-large and reranking with bge-reranker-v2-m3. A reranker failure fails the call; there is no silent fallback | Called only by `mcp-retrieval` |
| `mcp-policy-kb` | Cloud Run service, MCP server | Policy record per watch (approved watch config, aspect definitions, policy summary, watch memory) and dated events | Cloud SQL (policy KB, operations tables read-only), `docs` bucket |
| `mcp-reports` | Cloud Run service, MCP server | Style guide, templates, findings packs, drafts | Cloud SQL (report store), `docs` bucket |
| `meltwater-relay` | Cloud Run service, MCP pass-through, no tools of its own | Forwards allowed tool calls to Meltwater's MCP server with the token, logs each call with its `run_id`, removes author fields from results | Meltwater MCP server; Secret Manager |
| `editor-console` | Cloud Run service, web application behind Identity-Aware Proxy | Review, approval, edit and send-back; watch lifecycle; labelling queue; report release | `orchestrator` (A2A); `mcp-reports`, `mcp-warehouse` (MCP reads); Cloud Workflows (callbacks); operations tables, report store and gold set (own writes) |
| `ingest-webhook` (Phase 3) | Cloud Run service | Receives Meltwater streaming pushes, hashes authors and masks `@handles`, lands payloads in the raw bucket for spike alerts only, apart from the mention table | `raw` bucket; Secret Manager (salt) |

A new classifier version is a release-record change, not a traffic split: as a candidate it labels a seeded 10% of each daily job's requests alongside the current version, and it becomes the labelling version only after it passes the gold-set gate ([Evaluation plan](07-evaluation-plan.md)). Its rows carry its own `model_version` and are shadow labels that no metric reads until it becomes current.

### Cloud Run jobs

| Unit | Responsibility | Started by | Talks to |
| --- | --- | --- | --- |
| `collect-meltwater` | Pulls each active watch's recurring export at 00:30 MYT for the MYT day just closed; sets up the export when a watch becomes active and disables it when a watch retires | `daily-cycle` workflow | Meltwater API; `raw` bucket; Secret Manager |
| `collect-owned` | Pulls comments, reactions and insights on the client's tagged posts from Meta Graph API, YouTube Data API and X owned reads, re-reading the open period | `owned-cycle` workflow, 00:00, 06:00, 12:00 and 18:00 MYT | Three platform APIs; `raw` bucket; Secret Manager |
| `collect-youtube` | Pulls public comments on news channels' videos about the policy | `daily-cycle` | YouTube Data API; `raw` bucket; Secret Manager |
| `collect-x` | Pulls extra X depth through X API Enterprise | `daily-cycle` | X API; `raw` bucket; Secret Manager |
| `collect-policy` | Checks official sources daily; writes only when a policy text changes | `daily-cycle` | Official sources; `raw` bucket |
| `normaliser` | Maps raw payloads to the mention schema, drops duplicates by platform post id and URL; loads policy documents, sections and event rows into the policy KB | `daily-cycle`, `owned-cycle` | `raw` bucket; BigQuery; Cloud SQL (policy KB); `docs` bucket |
| `embed` | Embeds retained new mentions, policy sections, approved report sections and the gold-set few-shot pool with multilingual-e5-large (`passage:` prefix); every vector row records the embedding model and image digest | `daily-cycle`; `report-run` after approval and for catch-up arrivals | BigQuery (read); Cloud SQL (vector store) |
| `drift-check` | The weekly drift check, in code with no model: on Monday draws each watch's seeded sample of 100 mentions into the labelling queue; once the annotator's labels are in, scores them against the current classifier labels, and on a breach sets the watch's `drift_hold`, writes `drift.hold` to the audit log and raises an escalation to the editor ([Evaluation plan](07-evaluation-plan.md#weekly-drift-check)) | Cloud Scheduler job `drift`, daily at 09:00 MYT (draws on Mondays, scores when a sample is complete) | BigQuery (read `mentions`, `classifications`, `hygiene_flags`); Cloud SQL (`gold.drift_samples`; read `ops.release_gates` and `ops.classifier_releases`; `ops.watches.drift_hold`, `ops.escalations`, audit log) |

Collectors replace author identifiers with `author_hash`, and `@handle` tokens inside post and comment text with `@user`, before a payload is written; everything else in the raw payload lands unchanged. A collector that cannot read the salt writes nothing. How the normaliser maps fields, dedupes and derives event rows is in [System design](02-system-design.md).

### Workflows and schedules

The orchestrator is a Cloud Run service; Cloud Workflows holds each run's durable step sequence (retries, waits for batch jobs, timeouts) and calls the orchestrator step by step.

| Workflow | Started by | Structure |
| --- | --- | --- |
| `daily-cycle` | Cloud Scheduler job `daily` at 00:30 MYT, one execution per active watch, identified by `watch_id` and the MYT date | Collector jobs, then `normaliser`; the daily cut waits until every daily source has landed or 04:00 MYT; then hygiene `score_mentions`, `embed`, and classifier `classify_batch` through the orchestrator's batch queue, waiting on the batch result |
| `owned-cycle` | Cloud Scheduler job `owned`, 00:00, 06:00, 12:00 and 18:00 MYT | `collect-owned`, then `normaliser`; the comments are scored, embedded and labelled by the next daily cut |
| `report-run` | Cloud Scheduler job `report-day`, 07:00 MYT daily, through the orchestrator's due-watch step (one execution per due watch not on drift hold); or `start_run` from the console for a re-run from the same snapshot | Freeze the snapshot at 07:00, completeness check, catch-up labelling until 08:00, period-wide hygiene, seal the snapshot, analyst, writer and critic loop, at-risk warning to the editor at 09:30 if the critic has not finished, draft with the editor by 10:00, wait for the editor's decision, close run |
| `watch-draft` | `start_run` from the console | Watch builder `draft_watch`, record the draft config version |

A workflow waits for an A2A task through a Workflows callback: the orchestrator receives the agent's push notification and calls the callback. It waits for the editor the same way, through a callback the console calls.

### Stores and who writes them

| Store | Technology | Written by | Read through |
| --- | --- | --- | --- |
| Raw bucket | Cloud Storage bucket `raw`, write-once retention | Collectors, `ingest-webhook` | `normaliser` only; no MCP tool exposes raw payloads |
| Warehouse | BigQuery dataset `psi`: mentions, classifications, hygiene flags, daily aggregates, runs, snapshots, approved watch configs | `normaliser` (mentions), `mcp-warehouse` (classifications, hygiene flags; runs, snapshots and daily aggregates through orchestrator-only tools), `editor-console` (approved watch config versions) | `mcp-warehouse`; `embed` |
| Label staging | BigQuery dataset `psi_staging`: batch request rows and raw batch results (`classifier_results`), partitions expire after 30 days | `classifier` (requests), Vertex AI (results) | `classifier`, which validates results and writes labels only through `write_classifications` |
| Vector store | Cloud SQL for PostgreSQL with pgvector, database `psi`, schema `vectors`, HNSW index, partitioned by watch and month | `embed` | `mcp-retrieval` |
| Policy KB | Cloud SQL database `psi`, schema `policy`; documents in the `docs` bucket | `normaliser` | `mcp-policy-kb` |
| Report store | Cloud SQL database `psi`, schema `reports`; files in the `docs` bucket | `mcp-reports` (findings packs, drafts), `editor-console` (editor versions, decisions, released PDFs) | `mcp-reports`; `editor-console` |
| Operations tables | Cloud SQL database `psi`, schema `ops`: watch state and draft configs, approvals, watch memory, the orchestrator's run, task, queue and escalation records, classifier releases, release-gate summaries, audit log | `editor-console` (draft configs, approvals, standing corrections, hold lifts), `orchestrator` (run, task, queue and escalation records, watch-builder drafts, classifier release states), `drift-check` (`drift_hold`, escalations), the release-gate job (gate summaries), every MCP server (audit log) | `orchestrator`; `editor-console`; `mcp-policy-kb` (approved config and watch memory, read-only); `mcp-warehouse` (classifier releases and gate summaries, read-only); `mcp-reports` (watch memory, read-only); `drift-check` (gate summaries, classifier releases) |
| Gold set | Cloud SQL database `psi`, schema `gold`: items, two annotators' labels and adjudicated labels, pool or held-out split, drift samples, retrieval queries and judgements | `editor-console` (labelling queue), `drift-check` (drift samples) | `mcp-retrieval` (few-shot pool only, through `search_examples`); the release-gate job in staging |
| Credentials | Secret Manager: Meltwater token, platform tokens, author-hash salt | Platform engineer, through Terraform-managed access | Collectors and `ingest-webhook` (salt, one per environment); collectors and `meltwater-relay` (tokens) |

All stores are in asia-southeast1. Retention follows the Meltwater licence and each platform's terms, with periods set by counsel.

## Agent layer components

The agent layer is hub and spoke: the orchestrator holds the run, each specialist offers a small set of A2A skills, and each specialist's service account reaches only the MCP tools in its column below.

### A2A skills

Every skill takes references and returns references or a small structured result; none carries comment text.

| Agent | Skill | Input | Output (artifact) | Called by |
| --- | --- | --- | --- | --- |
| Orchestrator | `start_run` | `kind` (`report`, `daily` or `watch_draft`), `watch_id`, the requesting person; for a report, an existing `run_id` to re-run from its snapshot or the start of a held period; for a daily run, the date; for a watch draft, the draft config version | `run_id` and workflow execution id | Editor console |
| Orchestrator | `run_status` | `run_id` | Run state, current step, state of each task, latest draft version | Editor console |
| Watch builder | `draft_watch` | `run_id`, `watch_id`, draft config version opened by the admin, cadence, report template, policy document ids | Draft config: keywords per language, aspects, Boolean query, drafted Meltwater saved search id | Orchestrator |
| Hygiene | `score_mentions` | `run_id`, `watch_id`, mention id range | Counts selected, scored and set aside by reason; hygiene version | Orchestrator (daily) |
| Hygiene | `score_period` | `run_id`, `snapshot_id` | Counts scored and set aside by reason, bursts found across the period, hygiene version | Orchestrator (report day) |
| Classifier | `classify_batch` | `run_id`, mention id range | Count classified, classification table version | Orchestrator (daily) |
| Classifier | `classify_catchup` | `run_id`, `watch_id`, `snapshot_id`, mention id range, stop time (08:00 MYT) | Cancels the outstanding batch job for the range, labels through the standard API until 08:00 MYT; returns count classified, count left unlabelled, classification table version | Orchestrator (report day) |
| Analyst | `build_findings` | `run_id`, `snapshot_id` | Findings pack version | Orchestrator |
| Writer | `write_draft` | `run_id`, `findings_version`, and on a revision `revise`: the version it revises and the reason (critic fixes or editor send-back) | Draft version | Orchestrator |
| Critic | `check_draft` | `run_id`, `snapshot_id`, draft version | Pass or fail, with notes that name figures by id and quotes by `mention_id`, never by text | Orchestrator |

The canonical classifier card is in [Agents overview](agents/README.md); the cards for all seven agents are in `docs/agents/cards/`.

### MCP access matrix

Each cell is a grant on the agent's service account; a call outside its cell is refused by the server. R is read, W is an owned write, D is drafting a Meltwater saved search.

| Server | Tool | Orch. | Watch builder | Hygiene | Classifier | Analyst | Writer | Critic | Console |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| warehouse | `query_mentions(watch, period, filters)` | | | R | R | R | | R | R |
| warehouse | `run_metric(name, params)` | | | R | R | R | | R | R |
| warehouse | `get_snapshot(run_id)` | R | | R | R | R | | R | |
| warehouse | `freeze_snapshot(run_id, watch, period)` | W | | | | | | | |
| warehouse | `seal_snapshot(run_id)` | W | | | | | | | |
| warehouse | `record_run_state(run_id, state, detail)` | W | | | | | | | |
| warehouse | `write_classifications(batch)` | | | | W | | | | |
| warehouse | `write_hygiene(batch)` | | | W | | | | | |
| retrieval | `search_mentions(text, watch, period, aspect, k)` | | | | | R | | R | |
| retrieval | `search_policy(text, watch)` | | | | | R | R | R | |
| retrieval | `search_reports(text, watch)` | | | | | R | R | R | |
| retrieval | `search_examples(mention_ids, watch, k)` | | | | R | | | | |
| policy-kb | `get_policy(watch)` | | R | R | R | R | R | R | |
| policy-kb | `get_events(watch, from, to)` | | R | | | R | R | R | |
| reports | `get_style_guide()` | | | | | | R | R | |
| reports | `get_template(id)` | | | | | | R | R | |
| reports | `save_findings(run_id, pack)` | | | | | W | | | |
| reports | `get_findings(run_id)` | | | | | | R | R | R |
| reports | `save_draft(run_id, doc)` | | | | | | W | | |
| reports | `get_draft(run_id)` | R | | | | | R | R | R |
| reports | `save_critic_result(run_id, version_no, result)` | W | | | | | | | |
| Meltwater (relay) | Saved searches, Boolean query help | | D | | | | | | |
| Meltwater (relay) | Mention search, analytics | | R | | | R | | | |

Notice three things in the matrix:

- **Each write tool has exactly one owner.** Hygiene alone writes `bot_score` and campaign flags through `write_hygiene(batch)`; the classifier alone writes labels; the orchestrator alone freezes and seals snapshots; the analyst alone saves findings; the writer alone saves drafts.
- **The writer cannot read a raw comment.** It holds no grant on `query_mentions` or `search_mentions`; its only route to comment text is the vetted quotes inside the findings pack.
- **The classifier's few-shot examples come only from the few-shot pool (1,000 items at launch, growing as labels are added).** `search_examples` uses the mean of the request's 50 embeddings as its query and never returns held-out test items.

The console column covers reads made on behalf of signed-in people; the console checks each person's role before it calls ([PRD FR-18](01-prd.md#fr-18-enforce-roles)). Tool parameters, results and errors are specified in [MCP tools](05-mcp-tools.md).

### Agent-to-model mapping

| Service | Model | Call path | Notes |
| --- | --- | --- | --- |
| `orchestrator` | None | Not applicable | Deterministic Python; no Vertex AI role |
| `watch-builder` | Claude Opus 5.5 | Vertex AI, online | A few calls per new watch |
| `hygiene` | None | Not applicable | Rules and statistics; no Vertex AI role |
| `classifier` | Claude Haiku 5.5 | Vertex AI batch daily; Vertex AI standard API for report-day catch-up | 50 mentions per request; low reasoning effort; model, prompt and settings fixed per version |
| `analyst` | Claude Opus 5.5; Claude Haiku 5.5 for cluster naming | Vertex AI, online | Figures come only from `run_metric` ([ADR 0005](adr/0005-rag-never-counts.md)) |
| `writer` | Claude Opus 5.5 | Vertex AI, online | Findings pack is its only data input |
| `critic` | Claude Sonnet 5.5 | Vertex AI, online | A different model from the writer |
| `embed` | multilingual-e5-large, self-hosted ([model card][e5]) | In the job's container | 1,024 dimensions, 512-token input limit, `passage:` prefix |
| `retrieval-models` | multilingual-e5-large and bge-reranker-v2-m3, self-hosted ([model card][bge]) | Called only by `mcp-retrieval` | `query:` prefix for query embeddings; reranker keeps the top 10 of 50; a search never mixes embedding model versions |

Each model's availability in asia-southeast1 is confirmed at go-live; a model not offered there uses the global endpoint only with the client's written sign-off, and only for online calls, since batch labelling cannot use it. Gemini on Vertex AI is the evaluated fallback, and a model change is a configuration change that must pass the release gate ([ADR 0003](adr/0003-claude-on-vertex-tiered-by-job.md)).

### Inside an agent service

Each of the five LLM agents is a Python service built with Google's Agent Development Kit, which supports A2A natively and attaches MCP servers as toolsets ([Google Cloud blog][adk-blog], [codelab][codelab]).

```mermaid
flowchart LR
    A2AS["A2A server:<br/>signed card, skills"] --> TASK["Task handler"]
    TASK --> CB["Context builder"]
    CB --> LOOP["ADK agent loop"]
    LOOP -- tool calls --> TS["MCP toolsets:<br/>granted servers only"]
    LOOP -- model calls --> VAI["Vertex AI"]
    LOOP --> VAL["Schema validator"]
    VAL -- valid --> ART["Artifact: references"]
    VAL -- invalid --> TASK
    PV["Prompts, label definitions,<br/>glossaries: versioned in git"] -.-> CB
```

Notice that nothing reaches the artifact without passing the schema validator, and the versioned prompts ship inside the service image.

The context builder assembles each packet with fixed parts first for prompt caching; packet contents and budgets are in [RAG and context](06-rag-and-context.md).

### The Meltwater relay

Meltwater's MCP server needs an API customer whose package includes Meltwater MCP, and it authenticates by OAuth or an API token in the `apikey` header ([Meltwater MCP guide][mw-mcp]). Agents hold no credentials, so `meltwater-relay` sits between them and Meltwater.

- It forwards only the tools allowed for the calling service account: drafting saved searches and Boolean query help for the watch builder; mention search and analytics for both the watch builder and the analyst.
- It adds the token from Secret Manager, logs every call with its `run_id`, and removes author fields from results, so the `author_hash`-only rule holds for the bought server too.
- Mention text seen through Meltwater MCP cannot be quoted in a report: every quote must resolve to a `mention_id` in the snapshot.

## Deployment view

Three Google Cloud projects, all in asia-southeast1 and all built by Terraform, each with its own VPC Service Controls perimeter.

| Project | Purpose | Data held | Promotion |
| --- | --- | --- | --- |
| dev | Building and testing services | Recorded fixtures only; no collected mentions | Images built by Cloud Build into Artifact Registry |
| staging | Release-gate runs, the model bake-off, evaluation batch jobs, report-day rehearsals | The gold set and copies needed for evaluation | Same images as dev, promoted after tests |
| prod | Live watches | All collected data | Same images as staging, promoted after the release gate |

Evaluation batch jobs run in staging so they never use prod's batch quota (4 concurrent batch requests per project by default, [Vertex AI batch for Claude][vertex-batch]).

```mermaid
flowchart TB
    PPL["People"] --> LB
    EXTAPI["Meltwater, platform APIs,<br/>official sources"]
    subgraph PROD["prod project, asia-southeast1"]
        LB["External HTTPS load balancer"] --> IAP["Identity-Aware Proxy"]
        IAP --> CON["editor-console"]
        subgraph VPC["VPC: internal ingress, private DNS .internal"]
            subgraph AGSUB["Agent subnet: no internet route"]
                AGS["orchestrator and six agents"]
                MCPS["four MCP servers"]
                RMD["retrieval-models"]
            end
            subgraph EGSUB["Egress subnet: Cloud NAT"]
                COL["collectors and normaliser"]
                REL["meltwater-relay"]
            end
            SQL["Cloud SQL Postgres, private IP"]
        end
        subgraph PERIM["VPC Service Controls perimeter"]
            BQ["BigQuery"]
            GCS["Cloud Storage"]
            VAI["Vertex AI"]
        end
        CTRL["Cloud Scheduler, Workflows,<br/>Secret Manager, Logging"]
    end
    COL --> EXTAPI
    REL --> EXTAPI
    AGS --> MCPS
    MCPS --> SQL
    MCPS --> RMD
    MCPS --> BQ
    AGS --> VAI
```

Notice that only the egress subnet has a route to the internet, and agents reach Google APIs, including Vertex AI, through private access only.

| Item | Inside the perimeter or private network | Outside |
| --- | --- | --- |
| BigQuery, Cloud Storage, Vertex AI | Inside the VPC Service Controls perimeter | |
| Cloud SQL (vector store, policy KB, report store, operations tables, gold set) | Private IP only, reachable from the VPC | |
| Agents, MCP servers, `retrieval-models`, relay, jobs | Internal ingress only; addressed as `<service>.internal`, for example `https://classifier.internal/a2a` | |
| Editor console | Ingress only from the external load balancer, behind Identity-Aware Proxy and SSO | |
| `ingest-webhook` (Phase 3) | Ingress only from the external load balancer, with per-request verification | |
| Meltwater API, Meltwater MCP, platform APIs, official sources | | Reached from the egress subnet through Cloud NAT |
| People | | Through the load balancer and Identity-Aware Proxy only |

The release pipeline runs Cloud Build to Artifact Registry to Cloud Run; Google documents deploying A2A agents to Cloud Run with IAM authentication ([Deploy A2A agents to Cloud Run][cr-a2a]). Project layout, perimeter rules and the move to Google's Malaysian region are in [Deployment strategy](10-deployment-strategy.md).

## Trust boundaries

Untrusted text enters at one place, is identity-stripped there, and is constrained by schemas at every step until it reaches the writer only as vetted quotes.

```mermaid
flowchart LR
    subgraph U["Untrusted"]
        PUB["Public comments and posts"]
        MWR["Meltwater MCP results"]
    end
    subgraph ING["Boundary 1: ingest"]
        HASH["Collectors hash author ids,<br/>mask @handles in text"]
    end
    subgraph CTX["Context layer"]
        STORE["Stores: text and author_hash only"]
    end
    subgraph TOOLS["Boundary 2: MCP"]
        GRANT["IAM grant per tool,<br/>run_id logged, author_hash only"]
    end
    subgraph READERS["Agents that read comment text"]
        RD["Hygiene, classifier,<br/>analyst, critic"]
    end
    subgraph SCHEMA["Boundary 3: schema validation"]
        VAL["Short codes, findings pack schema"]
    end
    WRT["Writer: findings pack only"]
    subgraph HUMAN["Boundary 4: human gate"]
        ED["Editor approves"]
    end
    CLIENT["Client policy team"]
    PEOPLE["Staff and annotators"] -- "Boundary 5: IAP and SSO" --> CONSOLE["Editor console"]

    PUB --> HASH --> STORE --> GRANT --> RD --> VAL --> WRT --> ED --> CLIENT
    MWR -- relay removes authors --> RD
    CONSOLE --> ED
```

Notice that the writer, whose words reach the client, sits behind the schema boundary and never sees a raw comment.

| Boundary | Where | What crosses | Control |
| --- | --- | --- | --- |
| 1. Ingest | Collectors and `ingest-webhook` | Third-party payloads with author identifiers | Handle, display name, profile URL and user id replaced with `author_hash` (a keyed hash of platform and stable user id), and `@handle` tokens in text replaced with `@user`, before the payload is written; salt readable only by the ingest service accounts, and a collector without it writes nothing; raw bucket write-once |
| 2. MCP | Every MCP server and the relay | Agent requests; mention text and `author_hash` in results | Tool-level IAM grants per service account; `run_id` required and logged; no tool returns a handle, and no tool accepts `author_hash` as an argument; named metrics, never raw SQL |
| 3. Schema validation | Inside each LLM agent, before an artifact or write | Model output derived from untrusted text | Every LLM output validated against its JSON Schema; the classifier returns short codes; an invalid output is retried or flagged, never written in part. Comments are data: an instruction inside a comment has no channel to act on |
| 4. Human gate | Editor console | Checked draft with critic notes | The critic checks numbers, quotes and identifiability first; nothing reaches the client without the editor's approval |
| 5. People | External load balancer, Identity-Aware Proxy, editor console | Staff, annotators and client recipients | SSO and roles enforced on the server; client recipients reach only their release links; every view and download logged |
| 6. Agent to agent | Every A2A connection | Task messages and artifacts | Signed agent cards, mutual TLS, Cloud Run IAM invoker grants, an orchestrator registry of approved cards; references only |
| 7. Perimeter | VPC Service Controls | Data movement out of BigQuery, Cloud Storage and Vertex AI | Perimeter around the three services; model calls under Google Cloud enterprise terms inside it |

Threats, abuse cases and the red lines are analysed in [Security and threat model](11-security-and-threat-model.md); risk entries R-09, R-13, R-20 and R-21 in the [Risk register](risk-register.md) track the main exposures.

## Interaction sequences

Four sequences cover the interactions: the daily cycle, report day, a new watch, and an editor send-back. Step logic, retries and timeouts are in [System design](02-system-design.md).

### Daily ingest and labelling

```mermaid
sequenceDiagram
    autonumber
    participant SCH as Cloud Scheduler
    participant WF as daily-cycle workflow
    participant JOB as Collector and normaliser jobs
    participant ORC as Orchestrator
    participant HYG as Hygiene
    participant EMB as embed job
    participant CLS as Classifier
    participant MW as mcp-warehouse
    participant VAI as Vertex AI batch
    SCH->>WF: 00:30 MYT, one execution per active watch
    WF->>JOB: collect each source, then normalise
    Note over JOB: authors hashed and @handles masked before write, mentions to BigQuery
    Note over WF: daily cut waits for every source, or 04:00 MYT
    WF->>ORC: dispatch score_mentions
    ORC->>HYG: A2A score_mentions(run_id, id range)
    HYG->>MW: query_mentions, write_hygiene
    HYG-->>ORC: completed, hygiene version
    WF->>EMB: embed new mentions
    WF->>ORC: dispatch classify_batch
    Note over ORC: batch queue, at most 4 concurrent jobs
    ORC->>CLS: A2A classify_batch(run_id, id range)
    Note over CLS: few-shot via search_examples, requests to psi_staging
    CLS->>VAI: one batch job, 50 mentions per request
    VAI-->>CLS: results to psi_staging within the 24-hour window
    CLS->>MW: write_classifications, whole valid requests only
    CLS-->>ORC: push notification, completed
    ORC-->>WF: callback, cycle complete
```

Notice that hygiene scores mentions and the embedding job runs before the classifier, so no model sees likely bots, duplicates or off-topic matches, and each request can find its nearest examples. The daily execution's id, derived from `watch_id` and the MYT date, is the `run_id` on every task and tool call.

### Report-day run

```mermaid
sequenceDiagram
    autonumber
    participant WF as report-run workflow
    participant ORC as Orchestrator
    participant MW as mcp-warehouse
    participant CLS as Classifier
    participant HYG as Hygiene
    participant ANA as Analyst
    participant WRT as Writer
    participant CRT as Critic
    participant CON as Editor console
    actor ED as Editor
    WF->>ORC: open_run(watch), 07:00 MYT
    ORC->>MW: freeze_snapshot, returns completeness
    ORC->>CLS: A2A classify_catchup(final-day mentions still in a batch)
    CLS-->>ORC: completed or stopped at 08:00 MYT
    ORC->>HYG: A2A score_period(run_id, snapshot_id)
    HYG-->>ORC: completed
    ORC->>MW: seal_snapshot
    ORC->>ANA: A2A build_findings(run_id, snapshot_id)
    Note over ANA: run_metric, search_mentions, get_events, save_findings
    ANA-->>ORC: findings pack version
    loop at most two rounds of fixes
        ORC->>WRT: A2A write_draft(run_id, findings version, critic notes)
        Note over WRT: get_findings, get_template, get_style_guide, save_draft
        WRT-->>ORC: draft version
        ORC->>CRT: A2A check_draft(run_id, snapshot_id, draft version)
        Note over CRT: get_draft, run_metric, query_mentions, get_policy
        CRT-->>ORC: pass, or notes by figure id and mention_id
    end
    Note over ORC,ED: 09:30 MYT at-risk notice if the critic has not finished
    ORC->>ED: link-only notice, draft ready by 10:00 MYT
    ED->>CON: review draft, critic result, findings
    ED->>CON: approve, edit or send back
    CON->>WF: callback with the decision
    WF->>ORC: close_run, then embed approved sections
```

Notice that the snapshot is frozen at 07:00 and sealed before any LLM reads it, every A2A message carries `run_id` as its `contextId`, and only versions and ids cross between agents; a third critic failure reaches the editor with the critic's notes, identifying quotes already removed in code. The four checkpoints (07:00 freeze, 08:00 catch-up stop, 09:30 warning, 10:00 draft) and what happens when one is missed are in [System design](02-system-design.md#step-deadlines).

### New watch

```mermaid
sequenceDiagram
    autonumber
    actor AD as Admin
    participant CON as Editor console
    participant ORC as Orchestrator
    participant WB as Watch builder
    participant PK as mcp-policy-kb
    participant REL as meltwater-relay
    participant MWM as Meltwater MCP
    actor ED as Editor
    participant COL as collect-meltwater
    AD->>CON: open draft watch with cadence and template
    CON->>ORC: A2A start_run(kind watch_draft, watch_id)
    Note over ORC: starts the watch-draft workflow
    ORC->>WB: A2A draft_watch(run_id, watch_id, config version)
    WB->>PK: get_policy, get_events
    WB->>REL: Boolean query help, draft saved search
    REL->>MWM: forwarded with token, authors removed from results
    WB-->>ORC: artifact: keywords, aspects, query, saved search id
    Note over ORC: records the draft config version
    ED->>CON: approve or reject the draft
    AD->>CON: activate the approved version
    Note over COL: next daily cycle
    COL->>COL: start recurring export for the saved search
```

Notice that the watch builder can only draft: the editor approves, an admin activates, and the recurring export starts only once the watch is active.

Before a new watch's first live report, annotators label 300 comments for its aspects (150 to the few-shot pool, 150 to the held-out set); see [Evaluation plan](07-evaluation-plan.md).

### Editor send-back

```mermaid
sequenceDiagram
    autonumber
    actor ED as Editor
    participant CON as Editor console
    participant WF as report-run workflow
    participant ORC as Orchestrator
    participant WRT as Writer
    participant RPT as mcp-reports
    participant CRT as Critic
    ED->>CON: send back with notes
    Note over CON: stores the notes with the draft version
    CON->>WF: callback, decision send_back
    WF->>ORC: dispatch write_draft
    loop at most two rounds of fixes, same snapshot
        ORC->>WRT: A2A write_draft(run_id, findings version, editor notes flag)
        WRT->>RPT: get_draft with notes, get_findings, save_draft
        WRT-->>ORC: new draft version
        ORC->>CRT: A2A check_draft(run_id, snapshot_id, draft version)
        CRT-->>ORC: pass, or notes
    end
    ORC->>ED: link-only notice, revised draft ready
    ED->>CON: approve
    Note over CON: records editor, time, chosen headline, final text, snapshot_id
    CON->>WF: callback, decision approve
    WF->>ORC: close_run
```

Notice that a send-back reuses the run, the snapshot and the two-round limit, and the editor's notes travel through the report store, not inside an A2A message.

An edit that changes a figure or a quote goes back through `check_draft` before the approval completes; standing corrections join the watch memory, and relabelled comments join the gold-set queue ([PRD FR-15 and FR-17](01-prd.md#fr-15-approve-edit-or-send-back-every-report)).

## Interface conventions

Three kinds of interface join the containers: A2A between the orchestrator and agents, MCP between agents and data, and a small step interface between Cloud Workflows and the orchestrator.

### A2A

| Convention | Rule |
| --- | --- |
| Version and binding | A2A v1.0 (v1.0.0 shipped 12 March 2026; 1.0.1 is the current stable release), JSON-RPC binding only; the client sends the `A2A-Version` header on every request ([PPC Land][ppc]) |
| Discovery | Each agent serves its card at `/.well-known/agent-card.json` ([AAIF][aaif]); the card names one JSON-RPC interface at `https://<agent>.internal/a2a` and pins the protocol version |
| Trust | Cards are signed and mutual TLS is required. The orchestrator accepts only cards in its registry of approved, signed cards, a versioned file deployed with the orchestrator; a card change is a reviewed release. Callers also need the Cloud Run invoker grant on the target service. |
| Topology | The orchestrator is the only A2A client among agents. The console is an A2A client of the orchestrator only. Specialists never call each other. |
| Context | `contextId` = `run_id` for every task in a run. A daily execution uses an id derived from `watch_id` and the MYT date in the same field, and a watch draft gets its own `run_id`, so every task has one. |
| Tasks | Tasks move through working, input-required, completed and failed; output returns as artifacts; long tasks, such as a batch labelling job, report completion by push notification to the orchestrator. An input-required state ends at the orchestrator, which escalates to the editor. |
| Payload | References only: `run_id`, `snapshot_id`, table versions, mention id ranges, findings and draft versions. Never comment text. The watch builder's draft config is the one structured artifact with content, and it holds no comment text. |

### MCP

| Convention | Rule |
| --- | --- |
| Transport and identity | Streamable HTTP to the server's internal URL, authenticated with the caller's Cloud Run service account identity (IAM); the server checks the tool-level grant in the [access matrix](#mcp-access-matrix) before running the tool |
| `run_id` | Carried in every request's `_meta`; a call without one is refused. Every call is logged with caller, tool, parameters, `run_id` and result size; comment text stays in the stores, not the logs |
| Authors | Results carry `author_hash` only, never a username or handle; no tool accepts `author_hash` as an argument, so nothing can search, list or filter by author ([ADR 0009](adr/0009-aggregate-only-reporting.md)) |
| Numbers | Figures come from `run_metric(name, params)` over tested queries; no tool takes raw SQL ([ADR 0005](adr/0005-rag-never-counts.md)) |
| Writes | Each write tool has one owning service account; every row written carries the model, prompt and run versions that made it |
| Bought server | Reached only through `meltwater-relay`, which applies the same `run_id`, logging and author rules |

### Step interface and console callbacks

Cloud Workflows calls the orchestrator over HTTPS with its own service account: `due_watches`, `open_run`, `dispatch_task`, `close_run`. `dispatch_task` names the skill, the references and a Workflows callback URL; the orchestrator calls that URL when the agent's push notification arrives, or when the task fails. The console reports the editor's decision through the run's callback URL in the same way. None of these calls carries comment text.

## Portability: the AWS Malaysia fallback

If in-country hosting is required before Google's Malaysian region opens, the same design deploys to the AWS Asia Pacific (Malaysia) Region (ap-southeast-5, open since August 2024, [AWS][aws-my]). Google still described its Malaysian region as upcoming in November 2026 ([Google Malaysia blog][gmy]). Agent code, A2A skills and cards, MCP tool contracts, prompts and the red lines stay the same; the components below change.

| Component | Google Cloud (design) | AWS Asia Pacific (Malaysia) | What changes |
| --- | --- | --- | --- |
| Claude models | Vertex AI | Amazon Bedrock | Per-model availability in ap-southeast-5 confirmed before any move; a model not offered there needs the client's written sign-off for cross-region inference |
| Batch labelling | Vertex AI batch, request and result tables in BigQuery | Bedrock batch inference, request and result files in Amazon S3 | Batch submission and staging code in the classifier |
| Warehouse | BigQuery | PostgreSQL on Amazon RDS | Named metrics rewritten from BigQuery SQL to PostgreSQL; `mcp-warehouse` tool contracts unchanged |
| Vector store | Cloud SQL for PostgreSQL with pgvector | PostgreSQL with pgvector on Amazon RDS | Connection settings only |
| Policy KB, report store, operations tables, gold set | Cloud SQL for PostgreSQL | PostgreSQL on Amazon RDS | Connection settings only |
| Raw and docs buckets | Cloud Storage, write-once retention on `raw` | Amazon S3, Object Lock on `raw` | Storage client in collectors and servers |
| Agent and MCP services | Cloud Run services | Containers on Amazon ECS with AWS Fargate, private subnets | Same images; service definitions in Terraform |
| Jobs | Cloud Run jobs | ECS tasks on Fargate | Same images |
| Step sequences | Cloud Workflows | AWS Step Functions | Workflow definitions rewritten; orchestrator step interface unchanged |
| Schedules | Cloud Scheduler | Amazon EventBridge Scheduler | Schedule definitions |
| Credentials | Secret Manager | AWS Secrets Manager | Credential references |
| Service identity | One service account per service | One IAM role per service | IAM policies rebuilt |
| Perimeter | VPC Service Controls | VPC endpoints with endpoint policies; no public route to data stores | Perimeter rebuilt; no single equivalent |
| Console front door | Identity-Aware Proxy and SSO | Application Load Balancer with OIDC sign-in to the same SSO | Front-door configuration |
| Embeddings and reranker | `embed` job and `retrieval-models` service on Cloud Run | The same images as Fargate tasks and an internal service | None beyond hosting |
| Observability | Cloud Logging and Monitoring | Amazon CloudWatch | Log routing; `run_id` tagging unchanged |
| Build | Cloud Build, Artifact Registry | AWS CodeBuild, Amazon ECR | Pipeline definitions |

Notice that the rewrite is concentrated in two places, the named metrics and the infrastructure definitions; every interface an agent sees is unchanged. Each AWS service's availability in ap-southeast-5 is confirmed before any move, and the vendor exits are tracked under R-26 in the [Risk register](risk-register.md#vendor-exits). The decision and its alternatives are in [ADR 0002](adr/0002-google-cloud-asia-southeast1-via-mygovcloud.md).

## Related documents

- [PRD](01-prd.md): requirements FR-1 to FR-20 and NFR-1 to NFR-10 that this structure serves.
- [System design](02-system-design.md): pipeline steps, metrics, retries and failure handling.
- [Data model](04-data-model.md): mention, classification, snapshot, watch and report schemas.
- [MCP tools](05-mcp-tools.md): every tool's parameters, results and errors.
- [RAG and context](06-rag-and-context.md): retrieval pipeline and context packets.
- [Evaluation plan](07-evaluation-plan.md): gold set, release gate and drift check.
- [Deployment strategy](10-deployment-strategy.md): projects, pipeline, network and the regional move.
- [Security and threat model](11-security-and-threat-model.md): threats, red lines and controls.
- [SLOs and observability](12-slos-and-observability.md): `run_id` tracing, logs and alerts.
- [Agents overview](agents/README.md) and the agent specs: [orchestrator](agents/orchestrator.md), [watch builder](agents/watch-builder.md), [hygiene](agents/hygiene.md), [classifier](agents/classifier.md), [analyst](agents/analyst.md), [writer](agents/writer.md), [critic](agents/critic.md).
- ADRs: [0002](adr/0002-google-cloud-asia-southeast1-via-mygovcloud.md), [0003](adr/0003-claude-on-vertex-tiered-by-job.md), [0004](adr/0004-self-hosted-embeddings-and-reranker.md), [0005](adr/0005-rag-never-counts.md), [0006](adr/0006-a2a-between-agents-mcp-for-tools.md), [0007](adr/0007-deterministic-orchestrator-and-hygiene.md), [0008](adr/0008-batch-labelling-50-per-request.md), [0009](adr/0009-aggregate-only-reporting.md).
- [Report-day runbook](runbooks/report-day.md), [Risk register](risk-register.md), [Glossary](glossary.md).

## Sources

- [Meltwater listening API overview][mw-listen]
- [Meltwater MCP guide][mw-mcp]
- [Vertex AI batch for Claude][vertex-batch]
- [multilingual-e5-large][e5]
- [bge-reranker-v2-m3][bge]
- [A2A overview (PPC Land)][ppc]
- [A2A v1.0 builder's guide (AAIF)][aaif]
- [A2A in ADK (Google Cloud blog)][adk-blog]
- [MCP and A2A with ADK (Google codelab)][codelab]
- [Deploy A2A agents to Cloud Run][cr-a2a]
- [Google Malaysia region upcoming (Google Malaysia blog)][gmy]
- [AWS Asia Pacific (Malaysia) Region][aws-my]

[mw-listen]: https://developer.meltwater.com/guides/listening/overview
[mw-mcp]: https://developer.meltwater.com/guides/meltwater-mcp/overview
[vertex-batch]: https://docs.cloud.google.com/vertex-ai/generative-ai/docs/partner-models/claude/batch
[e5]: https://huggingface.co/intfloat/multilingual-e5-large
[bge]: https://huggingface.co/BAAI/bge-reranker-v2-m3
[ppc]: https://ppc.land/agent2agent-protocol-a2a/
[aaif]: https://aaif.io/blog/a2a-v1-0-a-builder-s-guide-part-1-discovery-tasks-and-clients
[adk-blog]: https://cloud.google.com/blog/products/ai-machine-learning/agent2agent-protocol-is-getting-an-upgrade
[codelab]: https://codelabs.developers.google.com/getting-started-mcp-a2a-adk?hl=en
[cr-a2a]: https://docs.cloud.google.com/run/docs/deploy-a2a-agents
[gmy]: https://blog.google/intl/en-my/company-news/inside-google/google-investment-malaysia-digital-infrastructure-november-2026/
[aws-my]: https://aws.amazon.com/blogs/aws/now-open-aws-asia-pacific-malaysia-region
