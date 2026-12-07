# Roadmap

*Status: Development in progress · Not yet deployed · Deployment plan complete · Last updated: December 2026*

PSI is delivered in four phases separated by three gates, about 12 weeks from kickoff to three live watches. A phase ends when its gate's conditions are met, not on a date, and every duration here is a planning estimate. The design and deployment plan is complete, and development is in progress. Phase 1 builds one watch end to end behind the final A2A and MCP interfaces, so Phase 2 splits it into services without changing a contract.

## Contents

- [The plan at a glance](#the-plan-at-a-glance)
- [Phase 0: Access](#phase-0-access)
- [Phase 1: One watch](#phase-1-one-watch)
- [Phase 2: Full system](#phase-2-full-system)
- [Phase 3: Scale](#phase-3-scale)
- [What carries across phases](#what-carries-across-phases)
- [Conditions before any watch goes live](#conditions-before-any-watch-goes-live)
- [After Phase 3: candidates under consideration](#after-phase-3-candidates-under-consideration)
- [Not on the roadmap](#not-on-the-roadmap)
- [Related documents](#related-documents)
- [Sources](#sources)

## The plan at a glance

Each phase has a planning duration and a gate to leave it. The next phase starts only when the gate before it passes.

| Phase | Planning duration | What it builds | Gate to leave |
| --- | --- | --- | --- |
| 0 Access | about 2 weeks | Meltwater API and MCP package; Malaysian coverage confirmed in writing; residency approval; legal review starts | Coverage gaps known, residency approved |
| 1 One watch | about 6 weeks | The `fuel_subsidy` watch end to end in one process behind the final A2A and MCP interfaces; gold set of 1,500; model bake-off (Claude vs Gemini); reports hand-checked | All acceptance targets met; counsel signs off |
| 2 Full system | about 4 weeks | Agents split into A2A services; four in-house MCP servers; critic and watch builder; three watches live | Four weekly reports in a row pass with minor edits only |
| 3 Scale | ongoing | Monthly watches, spike alerts, editor drill-down | None: the phase is ongoing |

```mermaid
flowchart LR
    D["Design and deployment plan<br/>(complete)"] --> P0["Phase 0: Access<br/>about 2 weeks"]
    P0 --> G0{{"Gate 0<br/>coverage gaps known<br/>residency approved"}}
    G0 --> P1["Phase 1: One watch<br/>about 6 weeks"]
    P1 --> G1{{"Gate 1<br/>all acceptance targets met<br/>counsel signs off"}}
    G1 --> P2["Phase 2: Full system<br/>three watches live<br/>about 4 weeks"]
    P2 --> G2{{"Gate 2<br/>four weekly reports in a row<br/>minor edits only"}}
    G2 --> P3["Phase 3: Scale<br/>ongoing"]
    P0 -. legal review runs alongside .-> G1
```

Notice that every path into a new phase passes through a gate, and that counsel's review, which starts in Phase 0, must finish before Gate 1 can close.

The three timed phases add up to about 12 weeks (about 2, 6 and 4). A gate that is not met extends its phase, and the next phase waits.

## Phase 0: Access

**Objective.** Secure the data, the hosting approval and the legal review that every later phase depends on, and learn early what the data cannot see.

**Entry criteria.** Kickoff with the client, with the design and deployment plan in this repository as the baseline.

**Deliverables**

| Deliverable | What it contains |
| --- | --- |
| Meltwater API and MCP package | Today the client uses the Meltwater dashboard and file exports, not the API, so the API is procured here. The API is a paid add-on priced on export count, mention volume and daily analytics calls (Meltwater API pricing basis). Meltwater MCP needs an API customer whose package includes it (Meltwater MCP guide). |
| Coverage confirmation, in writing | Meltwater confirms its Malaysian coverage: Facebook, Instagram and TikTok comment text, and Malay, Chinese and Tamil outlets. |
| Coverage gap list | Every gap the confirmation reveals, written down. This list seeds the coverage and limits box of every report. |
| Residency approval, in writing | Hosting in asia-southeast1 (Singapore) approved by the client and JDN. Google's Malaysia region is not yet live; in November 2026 Google described it as upcoming (Google Malaysia region). |
| Legal review started | Counsel begins on how Malaysia's PDPA applies to the vendor operating the system, the residency approval, and retention periods. |
| `fuel_subsidy` saved search | One Meltwater saved search for the first watch, a national fuel-subsidy programme, so its weekly volume can be read. |
| Planning numbers replaced | Mentions per watch per week replaced by Meltwater volumes for the saved search; the infrastructure allowance (US$1,000 a month for up to three watches, a planning figure) confirmed in the Google Cloud pricing calculator. |
| Other access | Google Cloud bought through the MyGovCloud Cloud Framework Agreement; read access to the client's owned accounts (Meta Graph API, YouTube Data API, X owned reads); YouTube Data API and X API Enterprise access for public data; the owned-post tag (`tag:fuel_subsidy`) agreed with the client's media team. |

**Exit gate (Gate 0)**

| Criterion | Measure | Evidence |
| --- | --- | --- |
| Coverage gaps known | Each coverage item (Facebook, Instagram and TikTok comment text; Malay, Chinese and Tamil outlets) confirmed in writing or listed as a gap | Meltwater's written confirmation; the gap list |
| Residency approved | Singapore hosting approved in writing by both the client and JDN | The two written approvals |

Both conditions sit here for a reason. Phase 1 processes real public mentions in asia-southeast1, so residency must be approved before it starts. The gap list must exist before the first report, because every report states its gaps. Legal review only has to start in Phase 0; its sign-off closes Phase 1.

**Roles.**
- Development lead (the architect): runs the phase, writes the saved search, owns the gap list.
- The client: procures the Meltwater package and cloud, approves residency, grants owned-account access.
- JDN: approves residency in writing.
- Meltwater: supplies the package and the written coverage confirmation.
- Counsel: starts the legal review.
- Platform engineer: confirms the infrastructure allowance in the pricing calculator.

**Key risks.** The Meltwater API and MCP package is a procurement item and a tracked risk: Phase 1 cannot run on real data without it. Coverage may prove thin for one platform's comment text or one language's outlets; the gap is then stated in every report, not hidden. If in-country hosting is required before Google's Malaysian region opens, the same design deploys to the AWS Asia Pacific (Malaysia) Region (ap-southeast-5) with Postgres replacing BigQuery (AWS Malaysia region), which is a larger change than a redeploy. See the [risk register](risk-register.md).

## Phase 1: One watch

**Objective.** Prove the whole report run for one watch, `fuel_subsidy`, on real data, and prove the classifier labels at or above the human ceiling, before anything is split into services.

**Entry criteria.** Gate 0 has passed. The Meltwater export for the `fuel_subsidy` saved search is available.

**Deliverables**

| Area | Deliverable |
| --- | --- |
| Watch | `fuel_subsidy` configured by hand: keywords in four languages, six aspects (`price`, `allowance`, `eligibility`, `access`, `leakage`, `fiscal_savings`), weekly cadence, `weekly_briefing_v1` template. The editor approves it. The watch builder arrives in Phase 2. |
| Collectors | Plain code: Meltwater export daily, owned accounts every 6 hours, YouTube public daily, X daily, policy facts on change. Each raw payload lands unchanged in the raw bucket, then the normaliser maps it to the mention schema and drops duplicates by platform post id and URL. |
| Stores | Raw bucket, warehouse (BigQuery), vector store (Cloud SQL for PostgreSQL with pgvector), policy KB with the programme's official texts and dated event timeline, and report store. All in asia-southeast1, all in Terraform. |
| Agents, in one process | Orchestrator run steps, hygiene, classifier, analyst and writer. Each exposes its final A2A skill, for example the classifier's `classify_batch`. The critic and the watch builder arrive in Phase 2. |
| Tools, in process | The four in-house tool sets with their final names and schemas: warehouse (`query_mentions`, `run_metric`, `get_snapshot`, `write_classifications`, `write_hygiene`), retrieval, policy-kb and reports. The bought Meltwater MCP server serves the analyst. |
| Labelling | Classifier on Vertex AI Batch, 50 mentions per request, the day's mentions as one batch job; 30 nearest gold-set examples per batch. |
| Retrieval | Self-hosted multilingual-e5-large embedding job and bge-reranker-v2-m3; hybrid full-text and pgvector search; 200 labelled retrieval queries for the recall target. |
| Gold set | 1,500 Malaysian comments, stratified by language (Malay, English and Manglish, Chinese, Tamil) and by aspect. Two annotators label each item independently; a senior adjudicator settles disagreements. Split into a 1,000-item few-shot pool and a 500-item held-out test set. The human ceiling is computed per language. |
| Model bake-off | Claude and Gemini models scored on the held-out set. The winner per job is written into the Models section of the [system design](02-system-design.md). |
| Reports | Weekly `fuel_subsidy` reports, each with a coverage and limits box and the unweighted figure beside the weighted one. Each is hand-checked: every number recomputed from the snapshot with `run_metric`, every quote looked up by `mention_id`, and every quote read for identifiability. |
| Measured assumptions | The share removed before labelling measured against the planning 20%; the cost sections in [token economics](09-token-economics.md) recomputed from the measured values. |
| Gate record | Held-out scores against each target, with the `model_version` and `prompt_version` they came from, and counsel's written sign-off. |

Phase 1 has no critic, so the report checks run as recomputation with the same named metrics and a lookup by `mention_id`, with a person reading every quote. In Phase 2 the critic takes these checks over. Phase 1 reports are hand-checked working reports; the first live reports come after counsel's sign-off at Gate 1.

**Exit gate (Gate 1)**

Every acceptance target must be met, and counsel must sign off. The targets are the release gate from the [evaluation plan](07-evaluation-plan.md).

| Check | Target | Measured on |
| --- | --- | --- |
| Sentiment, Krippendorff's alpha per language | At or above the human ceiling for that language | 500-item held-out set |
| Stance on the policy and on the government | At or above the annotators' alpha | 500-item held-out set |
| Aspect detection | Macro-F1 of 0.80 or higher | 500-item held-out set |
| Sarcasm | Recall of 0.70 or higher on sarcastic items | 500-item held-out set |
| Retrieval | Recall@10 of 0.85 or higher | 200 labelled queries |
| Quotes in a report | 100% found by `mention_id` (hard fail) | Every Phase 1 report |
| Numbers in a report | 100% match a recomputation from the snapshot (hard fail) | Every Phase 1 report |
| Identifiable quotes | None (hard fail) | Every Phase 1 report |
| Counsel sign-off | Written sign-off on PDPA application to the vendor, residency approval and retention periods | Counsel's letter |

**Roles.**
- Development lead: builds the one-process system and runs the bake-off.
- Platform engineer: stores, Terraform, batch jobs, the embedding job.
- Two part-time annotators, contracted Chinese and Tamil annotators (two per language) and a senior adjudicator: the gold set and the 200 retrieval queries.
- Editor: approves the watch config, hand-checks every report.
- Counsel: completes the review and signs off.
- The client: its media team tags owned posts; it receives no live report until Gate 1 passes.

**Key risks.** The classifier may fall short of the human ceiling in one language, or miss the sarcasm recall target, and need prompt, glossary or model changes. Annotating 1,500 items plus 200 queries inside about 6 weeks is tight. The bake-off may favour a model not offered in asia-southeast1, which then needs the client's written sign-off for the global endpoint, or, for labelling, which runs in batch and cannot use it, a different in-region model. Counsel's review can hold Gate 1 even when every target is met. The measured pre-filter share may differ from 20%, which moves the cost figures. See the [risk register](risk-register.md).

## Phase 2: Full system

**Objective.** Turn the one-process build into the designed system: seven agent services over A2A, four in-house MCP servers, the critic and the watch builder, and three live watches.

**Entry criteria.** Gate 1 has passed, including counsel's sign-off. Before the first watch goes live, model availability in asia-southeast1 is confirmed for each model in use.

**Deliverables**

| Area | Deliverable |
| --- | --- |
| Agent services | Seven agent services, each with a signed agent card at `/.well-known/agent-card.json` (copies in `docs/agents/cards/`). JSON-RPC binding, mutual TLS, and an orchestrator registry that accepts only approved, signed cards. `contextId` equals `run_id`; messages carry references, never comment text. The orchestrator is a deterministic Cloud Run service with no LLM; each run's durable step sequence is a Cloud Workflows workflow, started by Cloud Scheduler, that calls it step by step. |
| MCP servers | warehouse, retrieval, policy-kb and reports, each a Cloud Run service behind IAM. Each agent's service account is granted only its servers, and every call is logged with `run_id`. The bought Meltwater MCP server serves the watch builder and the analyst. |
| Critic | Claude Sonnet 5.5. Checks every number against the snapshot, every claim against the policy KB, every quote against its `mention_id`, and identifiability. At most two rounds of fixes; a third failure goes to the editor with the critic's notes. |
| Watch builder | Claude Opus 5.5. Turns a new policy into a draft watch: keywords in four languages, aspects, Meltwater Boolean query. The editor approves; only admins change watches. |
| Watches | `fuel_subsidy` plus two further watches the client chooses, each drafted by the watch builder. Weekly cadence: report day is Monday, the run opens at 07:00 MYT, and the checked draft reaches the editor by 10:00 MYT. |
| Platform | Separate dev, staging and prod projects in Terraform. Cloud Build to Artifact Registry to Cloud Run; collectors and the embedding job as Cloud Run jobs. Internal ingress only, Cloud SQL on a private IP, VPC Service Controls around BigQuery, Cloud Storage and Vertex AI. The Meltwater token held in Secret Manager. Editor console behind Identity-Aware Proxy and SSO, with editor, analyst and admin roles. |
| Releases | A new classifier version first labels a seeded 10% of requests as shadow rows, and becomes the labelling version only after passing the gold-set gate. |
| Operations | Cloud Logging and Monitoring with every log line, tool call and model call tagged with `run_id`. Weekly drift check on 100 random labels; a score more than 0.05 below the gate pauses that watch's report. Editor edits and send-backs logged per watch. The four [runbooks](runbooks/report-day.md) walked through once before the first live watch. |

**Exit gate (Gate 2)**

| Criterion | Measure | Evidence |
| --- | --- | --- |
| Four weekly reports in a row pass with minor edits only | Four consecutive weekly reports of the `fuel_subsidy` watch, plus at least one report for each new watch, each passed by the critic, approved by the editor without a send-back, and changed by minor edits only. A minor edit is wording only: no figure, quote or finding changed | The editor's logged edits and send-backs; the critic's result per run; the report store, with each approved report's snapshot id |

**Roles.**
- Development lead: splits the agents, adds the critic and watch builder.
- Platform engineer: projects, pipeline, network, identity, observability.
- Editor: approves the two new watch configs and every report; the edit log is the gate's evidence.
- Admins: apply approved watch changes.
- The client: chooses the two further watches and receives the live reports.
- Annotators: run the weekly drift check and add new gold-set labels.

**Key risks.** The split can change behaviour if a contract drifts; recorded-fixture tests from Phase 1 rerun against the services. The two new watches bring aspects that the launch gold set does not cover, so before each new watch's first live report the annotators label 300 comments for its aspects (150 to the few-shot pool, 150 to the held-out set), and its aspect macro-F1 is measured on its own held-out items. The writer and critic may escalate often while the new watches settle, which loads the editor. A Meltwater outage or a failed batch job on report day threatens the 10:00 MYT draft. See the [risk register](risk-register.md).

## Phase 3: Scale

**Objective.** Extend the three-watch system to the forms the client needs beyond a weekly report, without changing the red lines or the release gate.

**Entry criteria.** Gate 2 has passed.

**Deliverables**

| Area | Deliverable |
| --- | --- |
| Monthly watches | Watches with `cadence: monthly` run the same report-day steps over a calendar month and add month-on-month trend lines. |
| Spike alerts | The Meltwater streaming webhook feeds the ingest service in real time and is used only for spike alerts to the editor. An alert is not a report: every figure still comes from a snapshot. |
| Editor drill-down | From any figure in a draft, the editor opens the named metric, the snapshot it ran on, and the mentions behind it. Mentions appear without names or handles, and there is no path from one account to its other mentions. |
| Ongoing evaluation | About 100 new gold-set labels a week from editor corrections and low-confidence items; the test set refreshed quarterly; a rising trend in send-backs triggers a prompt review. |

**Exit gate.** None: Phase 3 is ongoing. Each addition still meets the existing controls: a new model, prompt or glossary passes the release gate, and every feature stays inside the red lines in the [security and threat model](11-security-and-threat-model.md).

**Roles.** Development lead, platform engineer, editor, annotators and admins, as in Phase 2; the client sets each watch's cadence.

**Key risks.** A monthly run covers a calendar month, so the analyst's packet budget, sized for a weekly run, needs checking. Spike alerts can be noisy around coordinated bursts, which hygiene scores but the stream sees first. Drill-down sits closest to the line between aggregate reporting and individual look-up, so it uses the same MCP tools and the same `author_hash`-only rule. See the [risk register](risk-register.md).

## What carries across phases

Each phase leaves something fixed that later phases build on rather than redo.

| What | Set in | Why it carries |
| --- | --- | --- |
| A2A skills and MCP tool contracts | Phase 1 | Agents run in one process behind the final interfaces, so Phase 2 splits them into services without changing a contract. Recorded-fixture tests written in Phase 1 rerun unchanged against the services. |
| Model per job | Phase 1 bake-off | The bake-off decides the model for each job. Later changes, including a switch to the Gemini fallback, are configuration changes that must pass the release gate; see [ADR 0003](adr/0003-claude-on-vertex-tiered-by-job.md). |
| Gold set and human ceiling | Phase 1 | The 500-item held-out set gates every model, prompt and glossary change from then on. The set grows by about 100 labels a week and the test set is refreshed quarterly. |
| Versions on every row | Phase 1 | Prompts, label definitions and glossaries are versioned in git, and the version is stored on every row written, so a figure from any phase traces to the model and prompt behind it. |
| Snapshots and `run_id` | Phase 1 | Every figure traces to a `snapshot_id`; every tool call, model call and log line carries `run_id`. |
| Red lines in code | Phase 1 | Tools return `author_hash` only from the first tool built; the writer never sees raw comments. Later phases add features inside these rules, not exceptions to them. See [ADR 0009](adr/0009-aggregate-only-reporting.md). |
| Watch memory | Phase 1 | Editor corrections join the watch memory and the gold set, so a correction made once is not needed again. |
| Coverage gap list | Phase 0 | Every report's coverage and limits box states the gaps found in Phase 0, updated as coverage changes. |
| Measured planning numbers | Phases 0 and 1 | Meltwater volumes (Phase 0) and the pre-filter share (Phase 1) replace planning values, and the cost sections are recomputed from them. |
| Terraform | Phase 1 | Every resource is in Terraform, so the move to Google's Malaysian region when it opens is a redeploy and a data copy. That move follows the region's opening, not this roadmap. |

## Conditions before any watch goes live

These conditions come from different parts of the design. The roadmap places each one so that all are settled before the first live watch in Phase 2.

| Condition | Settled in |
| --- | --- |
| Meltwater's Malaysian coverage confirmed in writing, gaps listed | Gate 0 |
| Singapore hosting approved in writing by the client and JDN | Gate 0 |
| Every acceptance target met | Gate 1 |
| Counsel's sign-off on PDPA application, residency and retention | Gate 1 |
| Each model confirmed as offered in asia-southeast1, or the client's written sign-off for the global endpoint | Phase 2, before the first live watch |

## After Phase 3: candidates under consideration

These are candidates, not commitments. None has a phase, a gate or a date, and each would need a design change and its own ADR before joining the plan.

- **More than three watches.** Model tokens are a planning figure of about US$27.10 (RM 111) a month per watch at 100,000 mentions a week. The infrastructure allowance of US$1,000 a month covers up to three watches, so a fourth means re-sizing it. Vertex AI runs 4 concurrent batch requests per project by default (Vertex AI batch for Claude), so daily batch jobs would need staggering or a higher quota.
- **Glossary suggestions from editor corrections.** The system proposes slang glossary entries drawn from the editor's standing corrections. A person reviews each one, and a changed glossary ships only after passing the release gate.
- **Additional official sources.** Further official releases and dated records added to the policy KB, still licensed and official only ([ADR 0001](adr/0001-licensed-and-official-data-only.md)). When a watch's policy corpus passes 50,000 tokens, retrieval replaces whole-text policy context for that watch.
- **Prompt-caching savings in the cost figures.** Caching on online calls is not counted today, so the planning figures are conservative. Once measured, it could be added to the token economics.

## Not on the roadmap

These are outside the design at every phase, not deferred features.

- Monitoring, listing, profiling or searching for individual members of the public, or any feature that answers "who said this".
- Posting, replying, reporting or flagging content on any platform. The system only reads.
- Predicting votes. Every report states that online comment is not the whole population and says nothing about voting intention.
- Scraping, or any source that is not licensed or official.
- New languages or platforms as commitments. PSI reads Malay, English, Chinese and Tamil, including Manglish; any change would start as a candidate and pass the same gates.

## Related documents

- [PRD](01-prd.md): requirements, quality bars and constraints the phases deliver against.
- [System design](02-system-design.md): the design each phase builds, including the Models section the bake-off updates.
- [Architecture](03-architecture.md): layers, services and the A2A contract split in Phase 2.
- [Agents](agents/README.md): agent specs, A2A conventions and the [agent cards](agents/cards/classifier.json).
- [MCP tools](05-mcp-tools.md): the tool contracts fixed in Phase 1.
- [RAG and context](06-rag-and-context.md): retrieval built in Phase 1 and its recall target.
- [Evaluation plan](07-evaluation-plan.md): the gold set, human ceiling and release gate behind Gate 1.
- [Annotation guidelines](08-annotation-guidelines.md): how the Phase 1 gold set is labelled.
- [Token economics](09-token-economics.md): planning figures recomputed after Phases 0 and 1.
- [Deployment strategy](10-deployment-strategy.md): the Phase 2 platform and the region move.
- [Security and threat model](11-security-and-threat-model.md): red lines every phase stays inside.
- [SLOs and observability](12-slos-and-observability.md): the report-day targets live watches run against.
- [Risk register](risk-register.md): the risks named in each phase.
- [Glossary](glossary.md): watch, gold set, human ceiling, release gate and other terms used here.
- Runbooks: [report day](runbooks/report-day.md), [batch job failure](runbooks/batch-job-failure.md), [Meltwater outage](runbooks/meltwater-outage.md), [model rollback](runbooks/model-rollback.md).

## Sources

- Meltwater API pricing basis: https://help.meltwater.com/en/articles/4723223-exporting-your-data-with-the-meltwater-api
- Meltwater MCP guide: https://developer.meltwater.com/guides/meltwater-mcp/overview
- Vertex AI batch for Claude: https://docs.cloud.google.com/vertex-ai/generative-ai/docs/partner-models/claude/batch
- Google Malaysia region upcoming: https://blog.google/intl/en-my/company-news/inside-google/google-investment-malaysia-digital-infrastructure-november-2026/
- AWS Malaysia region: https://aws.amazon.com/blogs/aws/now-open-aws-asia-pacific-malaysia-region
