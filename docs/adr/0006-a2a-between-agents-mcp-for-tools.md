# ADR 0006: A2A between agents, MCP for tools

*Status: Development in progress · Not yet deployed · Deployment plan complete · Last updated: December 2026*

**Decision status:** Accepted, December 2026

PSI's agents hand work to each other only over A2A v1.0, and reach data and external APIs only through MCP servers. Each of the seven agents is its own Cloud Run service with a signed agent card; one MCP server is bought (Meltwater's) and four are built. Phase 1 runs its agents in one process behind these same interfaces, so Phase 2 splits them into services without changing a contract.

## Context

The seven agents differ in model, rhythm and risk. The orchestrator and hygiene are deterministic code ([ADR 0007](0007-deterministic-orchestrator-and-hygiene.md)). The classifier labels daily through Vertex AI Batch, and a new version labels a share of requests as shadow rows before it takes over. The report crew runs only on report day, between 07:00 and 10:00 MYT; the watch builder runs when a new policy arrives. Each must be released, scaled and replaced on its own terms.

Data access carries the hard requirements:

- Agents hold no credentials; the Meltwater token sits in Secret Manager ([NFR-5](../01-prd.md#nfr-5-security)).
- Every tool call is logged with its `run_id` ([FR-19](../01-prd.md#fr-19-keep-an-audit-log), [NFR-9](../01-prd.md#nfr-9-auditability)).
- Tools return `author_hash` only, never a username ([NFR-4](../01-prd.md#nfr-4-privacy-aggregate-only)).
- Figures come only from named metrics ([ADR 0005](0005-rag-never-counts.md)).

Comments are untrusted text ([R-20](../risk-register.md#security)), so a steered agent must reach no more than its own tools.

The team is small: a development lead and one platform engineer ([R-28](../risk-register.md#people)), so the connection between agents should be a published standard with framework support. ADK supports A2A natively and attaches MCP servers to an agent as toolsets, and Google documents deploying A2A agents to Cloud Run with IAM authentication. A2A v1.0.0 shipped on 12 March 2026; 1.0.1 is the current stable release.

## Decision

**A2A between agents.**

- Every agent is an A2A server on its own Cloud Run service, internal ingress only, with a signed card at `/.well-known/agent-card.json` (copies in [`docs/agents/cards/`](../agents/cards/)). Each card pins protocol version 1.0 in `supportedInterfaces`.
- PSI uses the JSON-RPC binding, and every client sends the `A2A-Version` header.
- Every connection uses mutual TLS. The orchestrator keeps a registry of approved, signed cards and refuses any other agent.
- The orchestrator is a deterministic Python service on Cloud Run with its own card (skills `start_run`, `run_status`). Cloud Scheduler starts each run; a Cloud Workflows workflow holds the step sequence and calls the orchestrator step by step. The orchestrator is the A2A client for every hand-off; specialist agents do not hand tasks to one another.
- `contextId` equals `run_id`, so a run's tasks can be listed or cancelled together. Tasks move through working, input-required, completed and failed, return output as artifacts, and report long work by push notification.
- Messages carry references (`run_id`, `snapshot_id`, table version, a mention id range), never comment text. The classifier's `classify_batch` skill, for example, takes a `run_id` and a mention id range and returns the count classified and the table version.

**MCP for every data and API access.**

| Server | Built or bought | Used by |
| --- | --- | --- |
| Meltwater, through `meltwater-relay` | Bought, remote | Watch builder, analyst |
| `warehouse` | Built | Orchestrator, hygiene, classifier, analyst, critic, editor console |
| `retrieval` | Built | Classifier, analyst, writer, critic |
| `policy-kb` | Built | Watch builder, hygiene, classifier, analyst, writer, critic |
| `reports` | Built | Orchestrator, analyst, writer, critic, editor console |

The four built servers run on Cloud Run behind IAM. Each agent's service account is granted only the servers that list it, and within each server only the tools the [access matrix](../03-architecture.md#mcp-access-matrix) gives it. Each write tool has one owner: `write_classifications` the classifier, `write_hygiene` hygiene, `freeze_snapshot`, `seal_snapshot`, `record_run_state` and `save_critic_result` the orchestrator, `save_findings` the analyst, and `save_draft` the writer. Meltwater MCP needs an API package that includes it, signs in by OAuth or an API token in an `apikey` header, and offers tools that depend on the package ([MCP tools](../05-mcp-tools.md)).

**Phasing.** In Phase 1 the agents run in one process: the orchestrator calls them through their final A2A skill interfaces, and they call tools by their final MCP names and schemas. The critic and watch builder join in Phase 2. Recorded-fixture tests from Phase 1 rerun unchanged against the Phase 2 services ([Roadmap](../roadmap.md)).

```mermaid
flowchart LR
  subgraph AG["Agent layer: A2A v1.0, mutual TLS, signed cards"]
    ORC["Orchestrator"]
    WB["Watch builder"]
    HY["Hygiene"]
    CL["Classifier"]
    AN["Analyst"]
    WR["Writer"]
    CR["Critic"]
  end
  subgraph TL["Tool layer: MCP, IAM per service account"]
    MW["Meltwater (bought)"]
    WH["warehouse"]
    RE["retrieval"]
    PK["policy-kb"]
    RP["reports"]
  end
  ORC --> WB
  ORC --> HY
  ORC --> CL
  ORC --> AN
  ORC --> WR
  ORC --> CR
  WB -.-> MW
  WB -.-> PK
  HY -.-> WH
  HY -.-> PK
  CL -.-> WH
  CL -.-> RE
  CL -.-> PK
  AN -.-> MW
  AN -.-> WH
  AN -.-> RE
  AN -.-> PK
  AN -.-> RP
  WR -.-> RE
  WR -.-> PK
  WR -.-> RP
  CR -.-> WH
  CR -.-> RE
  CR -.-> PK
  CR -.-> RP
  ORC -.-> WH
  ORC -.-> RP
```

Notice that every solid A2A arrow starts at the orchestrator, and no agent reaches mention, label or report data except along a dotted MCP arrow. The two bounded exceptions, the orchestrator's own `ops` control tables and the classifier's `psi_staging` dataset, are in [Architecture](../03-architecture.md#structural-rules).

## Alternatives considered

| Alternative | What it offers | Why rejected |
| --- | --- | --- |
| One monolithic agent holding every tool | The simplest build: one deploy, no network hops, one log stream. Phase 1 is close to this. | One service account would hold every tool, so a comment that steers any step reaches all of them. The classifier could not be released on its own, daily and report-day work could not scale apart, and every change would redeploy everything. Kept as the Phase 1 shape, not the target. |
| Direct database and API access from agents | Fewer services, lower latency, full query freedom | Credentials would live in agents. Logging with `run_id`, the `author_hash`-only rule and the named-metric rule would depend on each agent's code instead of one server per store, so one forgotten check leaks. |
| An in-house RPC contract or a message queue between agents | Works, and many systems are built this way; a queue gives durable delivery | PSI would define and maintain its own discovery, task states, cancellation by run, progress notifications and card signing; A2A v1.0 defines these and ADK supports it. Cloud Workflows already makes the step sequence durable. In its favour, this route avoids A2A churn ([R-25](../risk-register.md#operations)). |
| Agents exposed to the orchestrator as MCP tools | One protocol instead of two | MCP fits an agent calling tools on a server. PSI's hand-offs are long tasks between separately deployed, separately identified services, which needs the agent cards, signed identity, task states and push notifications A2A v1.0 defines. |

## Consequences

Positive:

- Each agent deploys, scales and rolls back alone, and the classifier's candidate versions run beside the current one without touching the other agents.
- Least privilege per agent: a steered agent reaches only its own servers ([R-20](../risk-register.md#security), [R-21](../risk-register.md#security)).
- One audit point per store: every data access passes an MCP server that logs it with `run_id` ([R-09](../risk-register.md#legal-and-governance)).
- A2A and MCP are open protocols, which keeps vendor exits real ([R-26](../risk-register.md#cost)).

Negative:

- **Operational overhead.** Seven agent services and four MCP servers each need an image, a service account, IAM bindings, dashboards and alerts; every agent also adds a card to sign and keep in the registry, and a mutual TLS certificate to rotate. This lands on one platform engineer ([R-28](../risk-register.md#people)).
- **Debugging spans services.** A failed run touches several tasks and servers, so tracing depends on `run_id` being on every log line, tool call and model call.
- **Latency.** Network hops and cold starts add time on report day; Phase 2 measures them against the 10:00 MYT draft deadline.
- **Protocol churn.** A2A v1.0 is new, and ADK's A2A support may change ([R-25](../risk-register.md#operations), exposure 6). PSI owns both ends of every call, pins the version and upgrades through staging.
- **The Phase 2 split is a migration.** Contracts can drift between in-process and networked behaviour; the recorded-fixture tests are the guard.

## How we will know it is working

| Check | Target or signal | Where it is tracked |
| --- | --- | --- |
| Card and transport checks | In staging, the orchestrator refuses an unsigned card, an unregistered card and a connection without mutual TLS, before each release | [Security and threat model](../11-security-and-threat-model.md) |
| Least privilege | Each agent's service account is refused by every MCP server that does not list it (IAM deny test in staging) | [Deployment strategy](../10-deployment-strategy.md) |
| Audit completeness | Zero MCP calls without a `run_id` ([R-21](../risk-register.md#security) early-warning signal) | [SLOs and observability](../12-slos-and-observability.md) |
| References only | Every A2A message validates against a schema that admits reference fields only; any comment text fails | [Agents overview](../agents/README.md) |
| Split without drift | Phase 1 recorded-fixture tests pass unchanged against the Phase 2 services | [Roadmap](../roadmap.md) |
| Timeliness and quality after the split | Weekly draft with the editor by 10:00 MYT; Gate 2's four weekly reports in a row with minor edits only | [Evaluation plan](../07-evaluation-plan.md), [Roadmap](../roadmap.md) |
| Protocol churn | A2A and ADK release notes reviewed; `A2A-Version` mismatches in logs ([R-25](../risk-register.md#operations)) | [Risk register](../risk-register.md) |

## Related documents

- [PRD](../01-prd.md): FR-19, NFR-4, NFR-5, NFR-9
- [Architecture](../03-architecture.md)
- [Agents overview](../agents/README.md), [Orchestrator](../agents/orchestrator.md), [Classifier](../agents/classifier.md)
- [MCP tools](../05-mcp-tools.md)
- [Deployment strategy](../10-deployment-strategy.md)
- [Security and threat model](../11-security-and-threat-model.md)
- [Roadmap](../roadmap.md), [Risk register](../risk-register.md)
- [ADR 0005](0005-rag-never-counts.md), [ADR 0007](0007-deterministic-orchestrator-and-hygiene.md), [ADR 0009](0009-aggregate-only-reporting.md)

## Sources

- [A2A overview (PPC Land)](https://ppc.land/agent2agent-protocol-a2a/)
- [A2A v1.0 builder's guide (AAIF)](https://aaif.io/blog/a2a-v1-0-a-builder-s-guide-part-1-discovery-tasks-and-clients)
- [A2A in ADK (Google Cloud blog)](https://cloud.google.com/blog/products/ai-machine-learning/agent2agent-protocol-is-getting-an-upgrade)
- [MCP and A2A with ADK (codelab)](https://codelabs.developers.google.com/getting-started-mcp-a2a-adk?hl=en)
- [Deploy A2A agents to Cloud Run](https://docs.cloud.google.com/run/docs/deploy-a2a-agents)
- [Meltwater MCP guide](https://developer.meltwater.com/guides/meltwater-mcp/overview)
