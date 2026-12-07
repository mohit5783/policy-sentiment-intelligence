# Agents

*Status: Development in progress · Not yet deployed · Deployment plan complete · Last updated: December 2026*

PSI's agent layer is seven Cloud Run services arranged as a hub and spoke: the orchestrator, which is deterministic code with no LLM, is the only service that hands tasks to the six specialists over A2A, and every agent reaches data only through MCP servers, apart from two bounded exceptions that touch no mention, label or report data: the classifier's batch staging dataset and the orchestrator's own control tables ([Architecture](../03-architecture.md#structural-rules)). Five of the seven agents call a Claude model; the orchestrator and hygiene call none. Every agent follows the same contract: A2A v1.0 over JSON-RPC with signed cards and mutual TLS, `contextId` equal to `run_id`, references instead of data, and schema-validated output. This page lists the agents, states the shared conventions once, and explains the template every agent spec follows.

## Contents

- [The seven agents](#the-seven-agents)
- [Hub and spoke](#hub-and-spoke)
- [Shared conventions](#shared-conventions)
- [Agent cards](#agent-cards)
- [How to read an agent spec](#how-to-read-an-agent-spec)
- [Related documents](#related-documents)
- [Sources](#sources)

## The seven agents

Each agent is one Cloud Run service with one service account, one signed card and a small set of A2A skills. The editor approves every report and every watch, but is a person, not an agent.

| Service | Job | Model | A2A skills | Spec | Card |
| --- | --- | --- | --- | --- | --- |
| `orchestrator` | Opens runs, freezes and seals snapshots, hands out tasks, tracks them, retries, escalates to the editor; keeps the card registry and the batch submission queue | None: deterministic Python ([ADR 0007](../adr/0007-deterministic-orchestrator-and-hygiene.md)) | `start_run`, `run_status` | [orchestrator.md](orchestrator.md) | [orchestrator.json](cards/orchestrator.json) |
| `watch-builder` | Turns a new policy into a draft watch: keywords in four languages, aspects, Meltwater Boolean query; the editor approves (Phase 2) | Claude Opus 5.5 | `draft_watch` | [watch-builder.md](watch-builder.md) | [watch-builder.json](cards/watch-builder.json) |
| `hygiene` | Scores bots, spam, duplicates, coordinated bursts and copy-paste waves; daily on new mentions, period-wide on report day | None: rules and statistics ([ADR 0007](../adr/0007-deterministic-orchestrator-and-hygiene.md)) | `score_mentions`, `score_period` | [hygiene.md](hygiene.md) | [hygiene.json](cards/hygiene.json) |
| `classifier` | Labels sentiment, aspects, stance, emotion and sarcasm, 50 mentions per request | Claude Haiku 5.5: Vertex AI Batch daily, standard API for report-day catch-up | `classify_batch`, `classify_catchup` | [classifier.md](classifier.md) | [classifier.json](cards/classifier.json) |
| `analyst` | Runs named metrics, ties spikes to events, clusters themes, picks representative quotes; saves the findings pack | Claude Opus 5.5 (Claude Haiku 5.5 names clusters) | `build_findings` | [analyst.md](analyst.md) | [analyst.json](cards/analyst.json) |
| `writer` | Drafts the briefing and eight headline variants from the findings pack | Claude Opus 5.5 | `write_draft` | [writer.md](writer.md) | [writer.json](cards/writer.json) |
| `critic` | Checks every number against the snapshot, every claim against the policy KB, every quote against its `mention_id`, and identifiability (Phase 2) | Claude Sonnet 5.5 | `check_draft` | [critic.md](critic.md) | [critic.json](cards/critic.json) |

The five LLM agents are Python services built with Google's Agent Development Kit (ADK), which supports A2A natively and attaches MCP servers as toolsets ([Google Cloud blog][adk-blog], [codelab][codelab]). The analyst, writer and critic form the report crew and run only on report day. In Phase 1 all agents run in one process behind these same skill and tool interfaces; the critic and watch builder join in Phase 2 ([Roadmap](../roadmap.md)).

## Hub and spoke

Two rules fix the topology, and both are enforced by identity rather than by convention.

1. **The orchestrator is the only A2A client of the specialists.** Specialists serve skills and never hand tasks to each other. Each specialist grants the Cloud Run invoker role to the orchestrator's service account only.
2. **The editor console is an A2A client of the orchestrator only.** It calls `start_run` and `run_status`, and nothing else over A2A. People reach PSI only through the console, behind Identity-Aware Proxy and SSO.

Cloud Workflows is not an A2A client. It drives each run's durable step sequence by calling the orchestrator's step interface (`due_watches`, `open_run`, `dispatch_task`, `close_run`) over HTTPS, and the orchestrator turns each dispatch into an A2A task ([Architecture](../03-architecture.md#step-interface-and-console-callbacks)).

```mermaid
flowchart LR
    CON["editor-console"] -- "A2A: start_run, run_status" --> ORC["orchestrator"]
    WF["Cloud Workflows"] -- "step calls" --> ORC
    subgraph SPEC["Specialist agents"]
        WB["watch-builder"]
        HY["hygiene"]
        CL["classifier"]
        AN["analyst"]
        WR["writer"]
        CR["critic"]
    end
    ORC -- A2A --> WB & HY & CL & AN & WR & CR
    subgraph MCPL["MCP servers"]
        MWH["mcp-warehouse"]
        MRT["mcp-retrieval"]
        MPK["mcp-policy-kb"]
        MRP["mcp-reports"]
        REL["meltwater-relay"]
    end
    MWMCP["Meltwater MCP server (bought)"]
    ORC -.-> MWH & MRP
    WB -.-> MPK & REL
    HY -.-> MWH & MPK
    CL -.-> MWH & MRT & MPK
    AN -.-> MWH & MRT & MPK & MRP & REL
    WR -.-> MRT & MPK & MRP
    CR -.-> MWH & MRT & MPK & MRP
    REL --> MWMCP
```

Notice that every solid A2A arrow into a specialist starts at the orchestrator, and every dotted MCP arrow follows the grants in the [MCP access matrix](../03-architecture.md#mcp-access-matrix); the writer has no path to `query_mentions` or `search_mentions`, so it never reads a raw comment.

## Shared conventions

Every agent spec assumes these rules and repeats only where an agent departs from them.

### A2A protocol

| Convention | Rule |
| --- | --- |
| Version | A2A v1.0. v1.0.0 shipped on 12 March 2026 and 1.0.1 is the current stable release ([PPC Land][ppc]). Every card pins `protocolVersion: "1.0"`, and every client sends the `A2A-Version` header. An upgrade goes through staging first ([R-25](../risk-register.md#operations)). |
| Binding | JSON-RPC 2.0 only. Each card names one interface at `https://<service-name>.internal/a2a`. |
| Discovery | Each agent serves its card at `/.well-known/agent-card.json` ([AAIF][aaif]). |
| Trust | Cards are signed and every connection uses mutual TLS; A2A v1.0 added signed cards, mutual TLS support dates from an earlier release, and PSI requires both. The orchestrator calls only agents whose signed card matches its registry of approved cards ([Orchestrator](orchestrator.md#card-registry)). Callers also need the Cloud Run invoker grant on the target service. |
| Message shape | A message carries one structured data part, `{"skill": "<skill id>", "input": {...}}`; `input` must validate against the skill's input schema in the agent's spec. An agent refuses a message that names a skill not on its card or whose input fails the schema. |
| Message ids | The orchestrator sets each message id to `<run_id>/<skill>/<dispatch sequence>/<attempt>`. An agent that receives a message id it has already accepted returns the existing task instead of starting a second one. |

### Runs, context and references

- **`contextId` = `run_id`.** Every task in a run shares one context, so a run's tasks can be listed or cancelled together. A daily execution carries `d-<watch_id>-<yyyymmdd>` in the same field, and a watch draft has its own id, so every task has a context ([Data model](../04-data-model.md#identifiers-and-conventions)).
- **References, never data.** Messages and artifacts carry ids and versions: `run_id`, `snapshot_id`, table versions, mention id ranges, findings pack and draft versions. They never carry comment text. Each skill's output schema admits reference fields only, and any comment text fails validation ([ADR 0006](../adr/0006-a2a-between-agents-mcp-for-tools.md)). The watch builder's draft config is the one artifact with content, and it holds no comment text.
- **Content travels through stores.** Findings packs, drafts, critic notes and editor notes are saved and read through the `reports` MCP server, so no agent passes another agent's text over A2A.

### Tasks

| Convention | Rule |
| --- | --- |
| States | A task moves through working, input-required, completed and failed; output returns as artifacts ([PPC Land][ppc]). |
| Long tasks | A task that can outlast one request, such as a daily `classify_batch` waiting on its Vertex AI batch job, reports completion by push notification to the orchestrator. The orchestrator re-reads the task before acting on a push. |
| input-required | No specialist needs a human answer mid-task in the designed flow. If one ever enters input-required, the orchestrator does not answer it: it escalates to the editor ([Orchestrator](orchestrator.md#escalation-rules)). |
| Failure reasons | A failed task carries one reason code: `invalid_input`, `bad_reference`, `schema_invalid`, `tool_unavailable`, `model_unavailable`, `deadline_reached` or `internal`. The orchestrator's escalation rules branch on these codes, never on free text. |

### Retries

Retries are layered so that each layer sees a failure once.

1. **Agent level: two retries.** Inside the agent, a failed model call, a refused tool call or a schema-invalid model output is retried twice, with exponential backoff for transient errors. The classifier's batch requests follow their own path instead: a schema-invalid request is retried once, then split into five requests of ten, then left to report-day catch-up, then flagged unlabelled ([ADR 0008](../adr/0008-batch-labelling-50-per-request.md)).
2. **Orchestrator level: one retry.** When a task fails or misses its step timeout, the orchestrator sends the same skill with the same references once more, as a new task in the same context.
3. **Then escalation.** A task that fails again ends the step; the orchestrator escalates to the platform engineer, and to the editor if a report-day checkpoint is at risk ([System design](../02-system-design.md#failure-handling-and-recovery)).

Model versions are pinned, never aliases. No agent and no retry switches to another model on an outage; a switch is a recorded configuration change by the platform engineer to a fallback that holds a current gate pass ([Model rollback runbook](../runbooks/model-rollback.md)).

### MCP

| Convention | Rule |
| --- | --- |
| Transport | Streamable HTTP to the server's internal URL, authenticated with the agent's own service account. |
| `run_id` | Carried in every request's `_meta`; a call without it is refused. Every call is logged with caller, tool, parameters, `run_id` and result size. |
| Grants | Each agent's service account holds only the tools in its column of the [MCP access matrix](../03-architecture.md#mcp-access-matrix); each write tool has exactly one owning agent. |
| Authors | Results carry `author_hash` only, and no tool accepts `author_hash` as an argument ([ADR 0009](../adr/0009-aggregate-only-reporting.md)). |
| Numbers | Every figure comes from `run_metric(name, params)` over a named, versioned metric; no tool takes SQL ([ADR 0005](../adr/0005-rag-never-counts.md)). |
| Credentials | Agents hold none. The Meltwater token lives in Secret Manager and only `meltwater-relay` and the `collect-meltwater` job read it. |

Tool parameters, results and errors are in [MCP tools](../05-mcp-tools.md).

### Model output and versions

- **Every LLM output is schema-validated** before it becomes an artifact or a write. Invalid output is retried as above and is never written in part.
- **Prompts, label definitions and glossaries are versioned in git** and ship inside the service image. The version that produced a row is stored on that row (`prompt_version`, `hygiene_version` for hygiene rules), and the snapshot pins the versions a run used.
- **Model, prompt and settings are fixed per version.** Calls name exact model versions, and each row records its `model_version`.
- **Comments are untrusted text.** An instruction inside a comment has no channel to act on: outputs are schema-checked, figures come from SQL, and the writer never sees raw comments ([R-20](../risk-register.md#security)).

### Logging

Every agent writes structured JSON logs to Cloud Logging. Each line carries `run_id`, `watch_id`, the task id, the skill, and the model and prompt versions where a model was called. Logs and the audit log hold ids, versions, counts and hashes, never comment text ([SLOs and observability](../12-slos-and-observability.md)).

## Agent cards

Each agent's card is a JSON file in [`cards/`](cards/), named after the service. All seven use version `0.1.0` (pre-release), one JSON-RPC interface pinned to protocol version 1.0, and a skills list with `id`, `name` and `description`. The repository copies are unsigned; signatures are added at deploy, and the orchestrator's registry accepts only signed cards.

The classifier's card shows the format:

```json
{
  "name": "classifier",
  "description": "Labels Malaysian social mentions for sentiment, aspect, stance, emotion and sarcasm",
  "version": "0.1.0",
  "supportedInterfaces": [{"protocolBinding": "JSONRPC", "protocolVersion": "1.0", "url": "https://classifier.internal/a2a"}],
  "skills": [{
    "id": "classify_batch",
    "name": "Classify a batch of mentions",
    "description": "Input: run_id and a mention id range. Output: count classified and the classification table version."
  }]
}
```

A skill's `description` states its input and output in one line; the full JSON Schemas live in the agent's spec, under A2A skills.

## How to read an agent spec

Every spec in this folder uses the same thirteen sections in the same order, so a reader can compare agents section by section. A section that does not apply to an agent stays in place and says why, as the orchestrator's model and prompt sections do.

| Section | What it holds |
| --- | --- |
| Purpose | The agent's one job, what it never does, and where it sits in the daily and report-day rhythms |
| A2A skills | Each skill on the card, with its input and output as JSON Schema and who calls it |
| MCP tools granted | The tools the agent's service account may call, read or write, and what it uses each for |
| Model and settings | Model and pinned version, call path, reasoning effort and other settings; "none" with the reason for the two code agents |
| Context packet | What the context builder puts in front of the model, part by part, with token budgets ([RAG and context](../06-rag-and-context.md)) |
| Procedure | The steps the agent takes for each skill, in order |
| Prompt outline | Section headings and rules of the prompt, not the full prompt |
| Output validation | The schemas and code checks every output passes before it leaves the agent |
| Failure modes | What can go wrong, how it is detected, what the agent does, who is told |
| Observability | Metrics, log events and alerts the agent emits, all tagged with `run_id` in logs |
| Security and privacy | Grants, identity, data the agent may and may not see, red lines it enforces |
| Testing | Fixture tests, evaluation against the gold set or replayed snapshots, and release checks |
| Related documents | Links to the docs, ADRs and runbooks the spec depends on |

## Related documents

- Agent specs: [orchestrator](orchestrator.md), [watch builder](watch-builder.md), [hygiene](hygiene.md), [classifier](classifier.md), [analyst](analyst.md), [writer](writer.md), [critic](critic.md)
- [Architecture](../03-architecture.md): containers, A2A skills, MCP access matrix, step interface
- [System design](../02-system-design.md): daily pipeline, report-day run, failure handling
- [Data model](../04-data-model.md): identifiers, runs, snapshots, findings pack schema
- [MCP tools](../05-mcp-tools.md): tool contracts
- [RAG and context](../06-rag-and-context.md): retrieval and context packets
- [Evaluation plan](../07-evaluation-plan.md): gold set and release gate
- [Security and threat model](../11-security-and-threat-model.md), [SLOs and observability](../12-slos-and-observability.md)
- ADRs: [0003](../adr/0003-claude-on-vertex-tiered-by-job.md), [0005](../adr/0005-rag-never-counts.md), [0006](../adr/0006-a2a-between-agents-mcp-for-tools.md), [0007](../adr/0007-deterministic-orchestrator-and-hygiene.md), [0008](../adr/0008-batch-labelling-50-per-request.md), [0009](../adr/0009-aggregate-only-reporting.md)
- [Glossary](../glossary.md), [Risk register](../risk-register.md)

## Sources

- [A2A overview (PPC Land)][ppc]
- [A2A v1.0 builder's guide (AAIF)][aaif]
- [A2A in ADK (Google Cloud blog)][adk-blog]
- [MCP and A2A with ADK (Google codelab)][codelab]
- [Deploy A2A agents to Cloud Run][cr-a2a]

[ppc]: https://ppc.land/agent2agent-protocol-a2a/
[aaif]: https://aaif.io/blog/a2a-v1-0-a-builder-s-guide-part-1-discovery-tasks-and-clients
[adk-blog]: https://cloud.google.com/blog/products/ai-machine-learning/agent2agent-protocol-is-getting-an-upgrade
[codelab]: https://codelabs.developers.google.com/getting-started-mcp-a2a-adk?hl=en
[cr-a2a]: https://docs.cloud.google.com/run/docs/deploy-a2a-agents
