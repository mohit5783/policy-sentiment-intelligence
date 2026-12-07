# Policy Sentiment Intelligence

*Status: Development in progress · Not yet deployed · Deployment plan complete · Last updated: December 2026*

Policy Sentiment Intelligence (PSI) is an agent-based system that turns public reaction to a government policy into a weekly or monthly sentiment report for a Malaysian public-sector client. It reads every public mention of a policy from licensed and official sources, labels each one in Malay, English, Chinese and Tamil, computes every figure in code, and drafts a briefing that a human editor approves before anything reaches the client.

This repository is the complete design: product requirements, system design, architecture, data model, agent and tool contracts, evaluation, economics, deployment and operations. The implementation is in progress in a private codebase, and the reports PSI will produce belong to the client, so neither source code nor sample reports are published here. Every accuracy figure in these documents is an acceptance target, and every cost is a planning figure; none is a measured result.

## Contents

- [The system at a glance](#the-system-at-a-glance)
- [How a week runs](#how-a-week-runs)
- [Key decisions](#key-decisions)
- [Key numbers](#key-numbers)
- [Delivery plan](#delivery-plan)
- [How to read this repository](#how-to-read-this-repository)
- [Document map](#document-map)
- [Author](#author)

## The system at a glance

PSI has four layers. Code collects and stores data; MCP servers are how agents read and write it; a deterministic orchestrator hands every task to six specialist agents over A2A; and one human editor approves every report.

```mermaid
flowchart TB
    subgraph SRC["Sources: licensed and official only"]
        MW["Meltwater export and API"]
        OWN["Client's own accounts"]
        YT["YouTube and X APIs"]
        POL["Official policy texts"]
    end
    subgraph DATA["Data and context layer"]
        RAW["Raw bucket, write-once"]
        BQ["BigQuery warehouse:<br/>mentions, labels, snapshots"]
        PG["Postgres with pgvector:<br/>embeddings, policy facts,<br/>reports, gold set"]
    end
    subgraph TOOLS["Tool layer: MCP servers"]
        MCP["warehouse · retrieval · policy-kb ·<br/>reports · Meltwater relay"]
    end
    subgraph AGENTS["Agent layer: A2A"]
        ORC["Orchestrator<br/>deterministic, no LLM"]
        WB["Watch builder"]
        HY["Hygiene<br/>rules, no LLM"]
        CL["Classifier"]
        AN["Analyst"]
        WR["Writer"]
        CR["Critic"]
    end
    ED["Human editor"]
    CLIENT["Client policy team"]

    SRC --> RAW --> BQ
    BQ --> PG
    ORC --> WB & HY & CL & AN & WR & CR
    WB & HY & CL & AN & WR & CR --> MCP
    MCP --> BQ & PG
    ORC --> ED
    ED -- "approved PDF" --> CLIENT
```

Notice that the orchestrator is the only agent that calls other agents, that agents reach mention, label and report data only through MCP tools, and that nothing reaches the client without the editor.

| Agent | What it does | Model |
| --- | --- | --- |
| [Orchestrator](docs/agents/orchestrator.md) | Opens runs, freezes snapshots, dispatches tasks, retries a failed task once, escalates to people | None: deterministic code on Cloud Run and Cloud Workflows |
| [Watch builder](docs/agents/watch-builder.md) | Drafts a new watch (keywords, sources, aspects) for the editor to approve | Claude Opus 5.5 |
| [Hygiene](docs/agents/hygiene.md) | Sets aside duplicates, likely bots and off-topic mentions, with a reason | None: rules in code |
| [Classifier](docs/agents/classifier.md) | Labels sentiment, aspects, stance, emotion and sarcasm, 50 mentions per batch request | Claude Haiku 5.5 |
| [Analyst](docs/agents/analyst.md) | Runs named metrics, finds drivers and clusters, builds the findings pack | Claude Opus 5.5 |
| [Writer](docs/agents/writer.md) | Drafts the briefing and eight headline variants; figures enter only as placeholders | Claude Opus 5.5 |
| [Critic](docs/agents/critic.md) | Recomputes every figure, matches every quote, checks identifiability and house style | Claude Sonnet 5.5, plus code checks |

## How a week runs

**Every day.** At 00:30 MYT, collectors pull the previous day's mentions for each active watch and replace every author identifier with a keyed hash before anything is written. By 04:00 MYT the day is cut; hygiene sets noise aside, the rest is embedded, and one Vertex AI batch job labels it. Report day therefore starts with the period already labelled.

**Report day.** At 07:00 MYT the orchestrator freezes a snapshot for each due watch. Catch-up labels the last few mentions until 08:00. The analyst computes every figure with named SQL metrics over that snapshot, the writer drafts, and the critic recomputes and checks everything, with at most two rounds of fixes. The checked draft reaches the editor by 10:00 MYT. The editor approves, edits or sends it back, then releases it as a PDF through a sign-in link to named recipients.

**Every week.** Annotators label a fresh sample of 100 of the week's mentions; if the classifier's agreement with them falls more than 0.05 below the release gate score, that watch's report pauses until a fix passes the gate.

## Key decisions

Each decision has an architecture decision record with the alternatives considered and the consequences.

| Decision | Why | Record |
| --- | --- | --- |
| Licensed and official data only; no scraping | Legal footing, and a missing source is stated, never filled | [ADR 0001](docs/adr/0001-licensed-and-official-data-only.md) |
| Google Cloud in asia-southeast1, through the government's cloud framework; AWS Malaysia as fallback | Data residency, procurement path, Claude on Vertex AI in-region where offered, confirmed per model at go-live | [ADR 0002](docs/adr/0002-google-cloud-asia-southeast1-via-mygovcloud.md) |
| Claude models tiered by job: Haiku labels, Sonnet critiques, Opus analyses and writes | The cheapest model that passes each job's release gate | [ADR 0003](docs/adr/0003-claude-on-vertex-tiered-by-job.md) |
| Self-hosted multilingual embeddings and reranker | Comment text stays in-region; Malay, Chinese and Tamil retrieval quality | [ADR 0004](docs/adr/0004-self-hosted-embeddings-and-reranker.md) |
| RAG never counts | Every number comes from a named SQL metric over a frozen snapshot; retrieval only finds evidence and quotes | [ADR 0005](docs/adr/0005-rag-never-counts.md) |
| A2A between agents, MCP for every data access | Signed agent cards, narrow tool grants per agent, one audited path to data | [ADR 0006](docs/adr/0006-a2a-between-agents-mcp-for-tools.md) |
| No LLM in workflow control or bot scoring | Same snapshot, same path, same figures on every re-run | [ADR 0007](docs/adr/0007-deterministic-orchestrator-and-hygiene.md) |
| Batch labelling, 50 mentions per request | Batching, model tiering and the pre-filter together make labelling about 1,355 times cheaper than one Opus call per mention | [ADR 0008](docs/adr/0008-batch-labelling-50-per-request.md) |
| Aggregate-only reporting, enforced in tools | No tool can answer "who said this"; the critic and editor check every quote | [ADR 0009](docs/adr/0009-aggregate-only-reporting.md) |

## Key numbers

All figures are targets or planning figures, set before go-live.

| | Figure | Detail |
| --- | --- | --- |
| Draft with the editor | By 10:00 MYT on report day | At most one late draft per watch per quarter ([SLOs](docs/12-slos-and-observability.md)) |
| Languages | Malay, English, Chinese, Tamil | Including Manglish code-switching, slang and sarcasm |
| Model cost per watch | About US$6.25 a week | US$2.37 labelling plus US$3.89 report crew, at 100,000 mentions a week ([Token economics](docs/09-token-economics.md)) |
| Model cost per watch per month | About US$27.10 (RM 111) | At the same planning volume |
| Running cost against a manual team | About RM 34,200 against RM 302,400 a month | One watch, staff included; a manual team would need about 56 people. The AI figure excludes a small per-item cost for Chinese and Tamil annotation |
| Gold set | 1,500 items | 1,000 for few-shot examples, 500 held out for the release gate ([Evaluation plan](docs/07-evaluation-plan.md)) |
| Aspect macro-F1 | 0.80 or higher | On every active watch's held-out set |
| Sarcasm recall | 0.70 or higher | Precision reported beside it |
| Retrieval recall@10 | 0.85 or higher | Over 200 judged queries |
| Hard fails | Zero | No wrong figure, mismatched quote or identifying quote in any replayed draft at the release gate; the critic runs the same checks on every live draft |

## Delivery plan

The design and deployment plan are complete. Delivery runs in four phases, each closed by a gate ([Roadmap](docs/roadmap.md)):

| Phase | Planning duration | Gate to leave |
| --- | --- | --- |
| 0 Access | About 2 weeks | Coverage gaps known; residency approved |
| 1 One watch | About 6 weeks | All acceptance targets met; counsel signs off |
| 2 Full system | About 4 weeks | Four weekly reports in a row pass with minor edits only |
| 3 Scale | Ongoing | None |

## How to read this repository

| If you have | Read |
| --- | --- |
| 10 minutes | This page, then the [PRD](docs/01-prd.md) goals and the [ADR index](docs/adr/README.md) |
| An hour, as an architect | [System design](docs/02-system-design.md), [Architecture](docs/03-architecture.md), [Agents](docs/agents/README.md), [MCP tools](docs/05-mcp-tools.md) |
| An hour, on the AI side | [RAG and context](docs/06-rag-and-context.md), [Evaluation plan](docs/07-evaluation-plan.md), [Annotation guidelines](docs/08-annotation-guidelines.md), [Token economics](docs/09-token-economics.md) |
| An interest in running it | [Deployment strategy](docs/10-deployment-strategy.md), [Security and threat model](docs/11-security-and-threat-model.md), [SLOs and observability](docs/12-slos-and-observability.md), the runbooks |

Every document starts with the same status line and links to its neighbours. Terms are defined in the [Glossary](docs/glossary.md); risks referred to as R-01 to R-29 are in the [Risk register](docs/risk-register.md).

## Document map

| Area | Documents |
| --- | --- |
| Product | [PRD](docs/01-prd.md) · [Roadmap](docs/roadmap.md) · [Risk register](docs/risk-register.md) · [Glossary](docs/glossary.md) |
| Design | [System design](docs/02-system-design.md) · [Architecture](docs/03-architecture.md) · [Data model](docs/04-data-model.md) · [Decision records](docs/adr/README.md) |
| AI | [Agents](docs/agents/README.md) and their [A2A cards](docs/agents/cards/) · [MCP tools](docs/05-mcp-tools.md) · [RAG and context](docs/06-rag-and-context.md) |
| Quality | [Evaluation plan](docs/07-evaluation-plan.md) · [Annotation guidelines](docs/08-annotation-guidelines.md) |
| Economics | [Token economics](docs/09-token-economics.md) |
| Operations | [Deployment strategy](docs/10-deployment-strategy.md) · [Security and threat model](docs/11-security-and-threat-model.md) · [SLOs and observability](docs/12-slos-and-observability.md) |
| Runbooks | [Report day](docs/runbooks/report-day.md) · [Batch job failure](docs/runbooks/batch-job-failure.md) · [Meltwater outage](docs/runbooks/meltwater-outage.md) · [Model rollback](docs/runbooks/model-rollback.md) |

## Author

Designed and led by Mohit Shrivastava.
