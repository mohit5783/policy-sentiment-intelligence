# MCP tools

*Status: Development in progress · Not yet deployed · Deployment plan complete · Last updated: December 2026*

Agents reach data only through five MCP servers: Meltwater's bought server, reached only through `meltwater-relay`, and four built servers (`warehouse`, `retrieval`, `policy-kb`, `reports`) that offer 21 tools between them. Five rules hold on every built tool: figures come from named metrics, never raw SQL; every call carries `run_id` in `_meta` and is refused without it; no tool accepts `author_hash` as an argument, and only two response views return it; no response schema has a handle field, which a contract test enforces; and every call writes one audit row of ids and parameters, never comment text. This document is the definitive list of tools and their contracts; agent specs refer to these names.

## Contents

- [Servers and rules](#servers-and-rules)
- [Transport, identity and authorisation](#transport-identity-and-authorisation)
- [Shared types](#shared-types)
- [Error model and retries](#error-model-and-retries)
- [`warehouse` server](#warehouse-server)
- [Named metric catalogue](#named-metric-catalogue)
- [`retrieval` server](#retrieval-server)
- [`policy-kb` server](#policy-kb-server)
- [`reports` server](#reports-server)
- [Meltwater through the relay](#meltwater-through-the-relay)
- [Access matrix](#access-matrix)
- [Audit record of a call](#audit-record-of-a-call)
- [Contract tests](#contract-tests)
- [Related documents](#related-documents)
- [Sources](#sources)

## Servers and rules

One server is bought and four are built; the relay is infrastructure in front of the bought server, not a fifth tool set ([Architecture](03-architecture.md#the-meltwater-relay)).

| Server | Cloud Run service | Store behind it | Tools | Writes |
| --- | --- | --- | --- | --- |
| Meltwater (bought, remote) | `meltwater-relay` (pass-through) | Meltwater's MCP server | Depend on the Meltwater package: saved searches, Boolean query help, mention search, analytics | Draft saved searches only, watch builder only |
| `warehouse` | `mcp-warehouse` | BigQuery datasets `psi` and `psi_staging` | `query_mentions`, `run_metric`, `get_snapshot`, `freeze_snapshot`, `seal_snapshot`, `record_run_state`, `write_classifications`, `write_hygiene` | Classifications (classifier), hygiene flags (hygiene), runs, snapshots and daily aggregates (orchestrator) |
| `retrieval` | `mcp-retrieval`, which alone calls `retrieval-models` | Cloud SQL schema `vectors` | `search_mentions`, `search_policy`, `search_reports`, `search_examples` | None |
| `policy-kb` | `mcp-policy-kb` | Cloud SQL schemas `policy` and `ops` (read-only), approved configs in `psi.watch_configs` (read-only) | `get_policy`, `get_events` | None |
| `reports` | `mcp-reports` | Cloud SQL schema `reports`, `psi-<env>-docs/reports/`; style guide and templates shipped in the image | `get_style_guide`, `get_template`, `save_findings`, `get_findings`, `save_draft`, `get_draft`, `save_critic_result` | Findings packs (analyst), drafts (writer), critic results (orchestrator) |

The five rules, and where each is enforced:

| Rule | Enforcement |
| --- | --- |
| Named metrics, not raw SQL | No input schema has a property that takes SQL, a table name or a column name. `run_metric` accepts only the 19 names in the [catalogue](#named-metric-catalogue); the SQL lives in the versioned metric library inside `mcp-warehouse` ([ADR 0005](adr/0005-rag-never-counts.md)). |
| `run_id` in `_meta` on every call | The server reads `_meta.run_id` before anything else. A call without it returns `RUN_ID_REQUIRED` and is audited as `denied`. A tool that also takes `run_id` as an argument refuses a value that differs from `_meta`, except `get_snapshot`, which may read another report run of the same watch, such as the previous one. |
| `author_hash` never an argument, returned only where the data model allows | No input schema has a property whose name contains `author`, and the server refuses any string argument shaped like a hash (64 hex characters) with `FORBIDDEN_ARGUMENT`. `author_hash` appears in exactly two response shapes: the `scoring` view of `query_mentions` (hygiene only, for duplicate and cross-account rules) and the `quote` view (analyst, critic and console, for mentions named by id, for the two-quotes-per-author check and [FR-18](01-prd.md#fr-18-enforce-roles) quote lookups). `author_signals` appear only in the `scoring` view. |
| No handle fields in any response | Every output schema sets `additionalProperties: false` at every level and contains none of the denied field names listed in [Contract tests](#contract-tests). The relay drops author fields from Meltwater results by field allow-list. |
| Every call audited, ids and parameters only | One `ops.audit_log` row per call with result `ok`, `denied` or `error`; free text is logged as its SHA-256 and length ([Data model](04-data-model.md#opsaudit_log)). A call whose audit row cannot be written fails. |

## Transport, identity and authorisation

Every built server speaks MCP over Streamable HTTP at `https://<service>.internal/mcp`, runs on Cloud Run with internal ingress only, and authorises each tool for each caller, not just each server.

```mermaid
flowchart LR
    C["Caller: agent, orchestrator or console"] --> IAM["Cloud Run IAM: invoker grant on the server"]
    IAM --> G["Tool grant: caller, tool, view"]
    G --> R["run_id present in _meta"]
    R --> V["Input schema and argument screen"]
    V --> X["Execute: named query or store call"]
    X --> O["Output schema and field allow-list"]
    O --> L["Audit row: ids and parameters"]
    L --> RES["Result to caller"]
    G -- denied --> L
    R -- missing --> L
    V -- invalid --> L
```

Notice that a refused call still produces an audit row, and that the output is checked against its schema before it leaves the server, so a field outside the schema can never reach an agent.

| Layer | Rule |
| --- | --- |
| Transport | MCP Streamable HTTP, JSON-RPC 2.0, one `tools/call` per request. MCP is stateless per request, so every request carries its own `_meta` ([MCP specification][mcp-basic]). In Phase 1 the agents run in one process and call the same tools in process, with the same names, schemas, grants and audit rows ([Roadmap](roadmap.md)). |
| Network | Internal ingress only, addressed as `https://mcp-warehouse.internal/mcp` and so on; the agent subnet has no internet route. Only `meltwater-relay` egresses, through Cloud NAT ([Architecture](03-architecture.md#deployment-view)). |
| Server-level identity | One service account per agent, per MCP server and for the console. Cloud Run's IAM invoker check admits only the service accounts granted that server; the server reads the caller's service account from the verified identity token. Agents hold no credentials. |
| Tool-level grant | Each server loads a grants file, generated from the [access matrix](#access-matrix) and deployed by Terraform, that maps service account to tool and, where a tool has views or subsets, to the views it may use. A call outside the grant returns `PERMISSION_DENIED`. `tools/list` returns only the caller's granted tools, which MCP allows because the tool set may vary with the authorisation on the request ([MCP specification][mcp-tools]); the writer's toolset therefore never lists `query_mentions`. |
| Console calls | The editor console calls on behalf of a signed-in person and adds `on_behalf_of` (SSO principal) and `role` (`editor`, `analyst`, `admin`) to `_meta`. The server trusts these only from the console's service account, applies the role rules in [Access matrix](#access-matrix), and audits the person as the actor. Annotators reach no MCP tool. |
| `_meta` keys | `run_id` (required); `a2a_task_id` (the A2A task the call serves, optional); `traceparent` (optional, for Cloud Trace); `on_behalf_of` and `role` (console only). These sit beside the protocol fields that MCP itself requires on every request. |

A request, for illustration:

```json
{
  "jsonrpc": "2.0",
  "id": 41,
  "method": "tools/call",
  "params": {
    "name": "run_metric",
    "arguments": {"name": "aspect_sentiment", "params": {"aspect": "allowance", "platform": null, "lang": null}},
    "_meta": {"run_id": "r-fuel_subsidy-w20270104", "a2a_task_id": "<task id>"}
  }
}
```

The server returns the tool's result in `structuredContent`, matching the tool's `outputSchema`, and the same JSON serialised in one text content block. The result's `_meta` carries `run_id` and the `audit_id` of the call.

## Shared types

All tool schemas use JSON Schema 2020-12, MCP's default dialect ([MCP specification][mcp-basic]), and refer to one common schema. Published tool definitions are bundled, with every `$ref` to `common.json` inlined, because MCP clients must not dereference network `$ref`s.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://psi.internal/schemas/mcp/common.json",
  "$defs": {
    "watch_id":       {"type": "string", "pattern": "^[a-z][a-z0-9_]*$", "maxLength": 64},
    "run_id":         {"type": "string", "pattern": "^(r-[a-z][a-z0-9_]*-[wm][0-9]{8}|d-[a-z][a-z0-9_]*-[0-9]{8}|wd-[a-z][a-z0-9_]*-v[0-9]+)$"},
    "report_run_id":  {"type": "string", "pattern": "^r-[a-z][a-z0-9_]*-[wm][0-9]{8}$"},
    "snapshot_id":    {"type": "string", "pattern": "^s-[a-z][a-z0-9_]*-[wm][0-9]{8}$"},
    "report_id":      {"type": "string", "pattern": "^rep-[a-z][a-z0-9_]*-[wm][0-9]{8}$"},
    "mention_id":     {"type": "string", "pattern": "^(facebook|instagram|tiktok|x|youtube|news|other):[A-Za-z0-9_.-]+(#[0-9]+)?$", "maxLength": 200},
    "figure_id":      {"type": "string", "pattern": "^F[0-9]{3}$"},
    "quote_id":       {"type": "string", "pattern": "^Q[0-9]{2}$"},
    "myt_datetime":   {"type": "string", "pattern": "^[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}:[0-9]{2}:[0-9]{2}$", "description": "MYT civil time (UTC+8), no offset"},
    "myt_date":       {"type": "string", "format": "date", "description": "MYT calendar day"},
    "instant":        {"type": "string", "format": "date-time", "description": "System instant, RFC 3339 with offset"},
    "period": {
      "type": "object", "additionalProperties": false, "required": ["start", "end"],
      "properties": {"start": {"$ref": "#/$defs/myt_datetime"}, "end": {"$ref": "#/$defs/myt_datetime"}},
      "description": "Half-open: start inclusive, end exclusive"
    },
    "platform":        {"enum": ["facebook", "instagram", "tiktok", "x", "youtube", "news", "other"]},
    "source":          {"enum": ["meltwater", "graph_api", "youtube_api", "x_api"]},
    "lang":            {"type": "string", "pattern": "^([a-z]{2}|und)$"},
    "aspect":          {"type": "string", "pattern": "^[a-z][a-z0-9_]*$"},
    "kind":            {"enum": ["post", "comment", "article", "chunk"]},
    "sentiment_label": {"enum": ["negative", "neutral", "positive"]},
    "stance":          {"enum": ["support", "oppose", "mixed", "none"]},
    "emotion":         {"enum": ["anger", "worry", "relief", "approval", "mockery", "none"]},
    "set_aside_reason": {"enum": ["duplicate", "likely_bot", "off_topic", null]},
    "page_token":      {"type": ["string", "null"], "maxLength": 512},
    "error_result": {
      "type": "object", "additionalProperties": false, "required": ["error"],
      "properties": {
        "error": {
          "type": "object", "additionalProperties": false,
          "required": ["code", "message", "retryable"],
          "properties": {
            "code": {"type": "string", "pattern": "^[A-Z][A-Z_]*$"},
            "message": {"type": "string", "maxLength": 300},
            "retryable": {"type": "boolean"},
            "retry_after_ms": {"type": ["integer", "null"], "minimum": 0},
            "details": {"type": "object", "additionalProperties": {"type": ["string", "number", "boolean", "null", "array"]}}
          }
        }
      }
    }
  }
}
```

Conventions that every tool follows:

- **Time.** Publication times and period bounds are MYT civil time; system instants are RFC 3339 with offset. Periods are half-open ([Data model](04-data-model.md#identifiers-and-conventions)).
- **Enumerations** use the canonical lower-case values: stance `support`, `oppose`, `mixed`, `none`; emotion `anger`, `worry`, `relief`, `approval`, `mockery`, `none`; sentiment label `negative`, `neutral`, `positive`, derived in code from the score (below −0.2 negative, above +0.2 positive).
- **Paging** uses an opaque `page_token`; results are in a stable order, so a page fetched twice is the same page.
- **No URLs of mentions** appear in any response: `psi.mentions.url` and `raw_uri` stay in the warehouse for lineage.
- **Versions out.** A tool that returns derived data names the version that made it: `metric_version`, `embedding_model`, `hygiene_version`, `model_version` and `prompt_version`.
- **Tool schemas below** show each tool's `inputSchema` and the success branch of its `outputSchema`. The published `outputSchema` is `{"oneOf": [<success>, common error_result]}`.

## Error model and retries

A tool either succeeds, or returns a tool execution error that names a fixed code and says whether a retry can help; agents never parse messages.

MCP distinguishes protocol errors, returned as JSON-RPC errors, from tool execution errors, returned as a result with `isError: true` ([MCP specification][mcp-tools]). PSI uses JSON-RPC errors only for an unknown tool or a malformed request; everything else is a tool execution error whose `structuredContent` is the common `error_result`. A Cloud Run IAM refusal is an HTTP 403 before MCP is reached.

Error messages are fixed text per code plus ids. A message never echoes an argument or stored text, so no comment can travel back to a model inside an error.

### Common error codes

| Code | Meaning | Retryable |
| --- | --- | --- |
| `RUN_ID_REQUIRED` | `_meta.run_id` missing | No |
| `RUN_ID_INVALID` | `run_id` malformed, or names a run that does not exist where one is required | No |
| `RUN_ID_MISMATCH` | An argument `run_id` differs from `_meta.run_id` (except on `get_snapshot`, for another run of the same watch), or `watch` or `period` disagree with the run | No |
| `PERMISSION_DENIED` | Tool, view, metric or option not granted to the caller (or to the console role) | No |
| `INVALID_ARGUMENT` | Input fails its schema or a semantic check; `details.path` names the argument | No |
| `FORBIDDEN_ARGUMENT` | An argument name contains `author`, or a string argument is shaped like an `author_hash` | No |
| `NOT_FOUND` | A named watch, run, snapshot, version, request or template does not exist | No |
| `LIMIT_EXCEEDED` | Page size, `k`, item count, period span or payload size above the tool's limit | No |
| `SNAPSHOT_NOT_SEALED` | The tool reads as of a snapshot that is frozen but not yet sealed | No |
| `SNAPSHOT_SEALED` | A write under a report `run_id` arrives after the seal; nothing is written | No |
| `ALREADY_EXISTS` | A write-once record already exists with different content; `details` names the existing version | No |
| `RESOURCE_EXHAUSTED` | Quota or rate limit (BigQuery, Cloud SQL connections, Meltwater) | Yes, after `retry_after_ms` |
| `UNAVAILABLE` | A dependency is down: BigQuery, Cloud SQL, `retrieval-models`, the audit log; `details.dependency` names it | Yes |
| `DEADLINE_EXCEEDED` | The tool's timeout passed | Yes |
| `INTERNAL` | A defect in the server | No |

Tool-specific codes are listed with each tool.

### Retries

Retries happen in code, in the shared PSI MCP client that every agent and the orchestrator use. A model never loops on a failed call.

1. **Retryable codes.** The client retries up to two times (three attempts in all) with exponential backoff from 1 second, doubling, with full jitter, capped at 30 seconds, and waits at least `retry_after_ms` when the server gives it. Every write tool is idempotent, so the same arguments can be sent again safely.
2. **Non-retryable codes.** The client returns the error at once. Inside an LLM agent's tool loop, `INVALID_ARGUMENT` and `LIMIT_EXCEEDED` go back to the model as a tool error so it can correct its call; every other code ends the step in code.
3. **Escalation.** When retries are spent, the agent fails its A2A task, and the orchestrator's task retries and escalation apply as set in [System design](02-system-design.md#failure-handling-and-recovery). No retry extends past a report-day checkpoint (08:00, 09:30, 10:00 MYT); the workflow's deadlines decide ([System design](02-system-design.md#step-deadlines)).
4. **Deadlines.** The client sets each call's deadline to the tool's timeout plus 5 seconds.
5. **Fail closed.** If a call's audit row cannot be written, the server returns `UNAVAILABLE` and withholds the result; the write the call made, if any, is idempotent, so the retry is harmless.

| Write tool | Idempotency key | A repeat with the same key |
| --- | --- | --- |
| `freeze_snapshot` | `run_id` | Returns the existing frozen pins, or the sealed snapshot if sealed; never re-freezes |
| `seal_snapshot` | `run_id` | Returns the existing seal |
| `record_run_state` | `run_id`, attempt, `state`, `step_id` | Returns the existing row |
| `write_classifications` | `request_id`; rows keyed (`mention_id`, `model_version`, `prompt_version`) | Inserts nothing ([Data model](04-data-model.md#classifications)) |
| `write_hygiene` | (`watch_id`, `mention_id`, `hygiene_version`, `pass`, `run_id`) | Inserts nothing ([System design](02-system-design.md#idempotency)) |
| `save_findings` | `run_id` and the pack's SHA-256 | Same pack: same version. Different pack: `ALREADY_EXISTS` with the existing version |
| `save_draft` | `run_id` and the doc's SHA-256 | Returns the same `version_no` |
| `save_critic_result` | `report_id`, `version_no` | Same result: no change. Different result: `ALREADY_EXISTS` |

## `warehouse` server

`mcp-warehouse` is the only path to BigQuery for agents, and the only place a number is computed.

| Tool | Callers | Purpose | Side effects |
| --- | --- | --- | --- |
| `query_mentions(watch, period, filters)` | Hygiene, classifier, analyst, critic, console | Read mention rows in one of three views | None |
| `run_metric(name, params)` | Hygiene, classifier, analyst, critic, console | Run one named metric over a sealed snapshot | None, except `theme_clusters` (below) |
| `get_snapshot(run_id)` | Orchestrator, hygiene, classifier, analyst, critic | Return a snapshot's pins and state | None |
| `freeze_snapshot(run_id, watch, period)` | Orchestrator | Fix the mention set and pins at 07:00 MYT; return the completeness check | Appends a `runs` row (`frozen`) |
| `seal_snapshot(run_id)` | Orchestrator | Fix `sealed_at`, counts and fingerprint; build daily aggregates | Appends `snapshots`, `daily_aggregates` and a `runs` row (`sealed`) |
| `record_run_state(run_id, state, detail)` | Orchestrator | Record every other run state change | Appends a `runs` row |
| `write_classifications(batch)` | Classifier | Merge one validated, staged request of up to 50 labels | Appends `classifications` rows |
| `write_hygiene(batch)` | Hygiene | Write bot scores, set-aside reasons and campaign flags | Appends `hygiene_flags` rows |

The server reads only through `psi.mentions_as_of` and the named metric library for anything snapshot-scoped ([Data model](04-data-model.md#reading-as-of-a-snapshot)). The three large tables require a partition filter, so every read tool takes a bounded period.

### `query_mentions`

Reads mentions for one watch and period in one of three views. Each view is a fixed projection; the caller's grant decides which views it may use.

| View | Granted to | Fields | Typical use |
| --- | --- | --- | --- |
| `labelling` | Classifier | Text and context for building requests | Selecting the day's unlabelled retained mentions |
| `scoring` | Hygiene | Labelling fields plus `source`, `author_hash`, `author_signals`, engagement, `is_owned`, the newest hygiene row of a named version, and, for a sealed snapshot, its label score | Duplicate, bot and burst rules; the period pass; hygiene replays |
| `quote` | Analyst, critic, console (editor and analyst roles) | Text, platform, language, media flag, snapshot status, the snapshot's labels and `author_hash` for named mentions | Checking that a quote resolves to a retained mention in the snapshot; labelling retrieval candidates; the two-per-author check; the editor's quote lookup |

```json
{
  "name": "query_mentions",
  "inputSchema": {
    "type": "object", "additionalProperties": false,
    "required": ["watch", "period", "view"],
    "properties": {
      "watch":  {"$ref": "common.json#/$defs/watch_id"},
      "period": {"$ref": "common.json#/$defs/period"},
      "view":   {"enum": ["labelling", "scoring", "quote"]},
      "hygiene_version": {"type": "string", "description": "View scoring only: the hygiene version whose newest row fills latest_hygiene"},
      "snapshot_id": {"$ref": "common.json#/$defs/snapshot_id", "description": "Restrict to the snapshot's mention set. Required for view quote, which also needs the snapshot sealed."},
      "filters": {
        "type": "object", "additionalProperties": false,
        "properties": {
          "mention_ids":   {"type": "array", "items": {"$ref": "common.json#/$defs/mention_id"}, "minItems": 1, "maxItems": 200, "uniqueItems": true},
          "loaded_window": {"type": "object", "additionalProperties": false, "required": ["after", "until"],
                            "properties": {"after": {"$ref": "common.json#/$defs/instant"}, "until": {"$ref": "common.json#/$defs/instant"}},
                            "description": "loaded_at in (after, until]: the mention id range of a daily cut or a catch-up"},
          "platform":      {"type": "array", "items": {"$ref": "common.json#/$defs/platform"}, "uniqueItems": true},
          "lang":          {"type": "array", "items": {"$ref": "common.json#/$defs/lang"}, "uniqueItems": true},
          "kind":          {"type": "array", "items": {"$ref": "common.json#/$defs/kind"}, "uniqueItems": true},
          "is_owned":      {"type": "boolean"},
          "retained_only": {"type": "boolean", "description": "Leave out mentions set aside by their newest hygiene row"},
          "unlabelled_for": {"type": "object", "additionalProperties": false, "required": ["model_version", "prompt_version"],
                             "properties": {"model_version": {"type": "string"}, "prompt_version": {"type": "string"}}},
          "unscored_for":   {"type": "object", "additionalProperties": false, "required": ["hygiene_version"],
                             "properties": {"hygiene_version": {"type": "string"}}}
        }
      },
      "page_size":  {"type": "integer", "minimum": 1, "maximum": 1000, "default": 500},
      "page_token": {"$ref": "common.json#/$defs/page_token"}
    }
  },
  "outputSchema": {
    "type": "object", "additionalProperties": false,
    "required": ["view", "snapshot_id", "mentions", "next_page_token"],
    "properties": {
      "view": {"enum": ["labelling", "scoring", "quote"]},
      "snapshot_id": {"type": ["string", "null"]},
      "mentions": {"type": "array", "items": {"oneOf": [
        {"$ref": "#/$defs/labelling_row"}, {"$ref": "#/$defs/scoring_row"}, {"$ref": "#/$defs/quote_row"}]}},
      "next_page_token": {"$ref": "common.json#/$defs/page_token"}
    },
    "$defs": {
      "labelling_row": {
        "type": "object", "additionalProperties": false,
        "required": ["mention_id", "platform", "kind", "lang", "published_at", "parent_id", "parent_title", "chunk_index", "text", "text_sha256", "is_owned"],
        "properties": {
          "mention_id": {"$ref": "common.json#/$defs/mention_id"},
          "platform": {"$ref": "common.json#/$defs/platform"},
          "kind": {"$ref": "common.json#/$defs/kind"},
          "lang": {"$ref": "common.json#/$defs/lang"},
          "published_at": {"$ref": "common.json#/$defs/myt_datetime"},
          "parent_id": {"type": ["string", "null"]},
          "parent_title": {"type": ["string", "null"]},
          "chunk_index": {"type": "integer", "minimum": 0},
          "text": {"type": "string"},
          "text_sha256": {"type": "string", "pattern": "^[0-9a-f]{64}$"},
          "is_owned": {"type": "boolean"}
        }
      },
      "scoring_row": {
        "type": "object", "additionalProperties": false,
        "required": ["mention_id", "platform", "source", "kind", "lang", "published_at", "parent_id", "parent_title", "chunk_index", "text", "text_sha256", "author_hash", "author_signals", "engagement", "is_owned", "latest_hygiene", "sentiment_score"],
        "properties": {
          "mention_id": {"$ref": "common.json#/$defs/mention_id"},
          "platform": {"$ref": "common.json#/$defs/platform"},
          "source": {"$ref": "common.json#/$defs/source"},
          "latest_hygiene": {
            "type": ["object", "null"], "additionalProperties": false,
            "description": "Newest hygiene row of the version in hygiene_version; null when there is none, or when hygiene_version is not given",
            "required": ["pass", "bot_score", "set_aside_reason", "flags", "burst_id"],
            "properties": {
              "pass": {"enum": ["daily", "catchup", "period"]},
              "bot_score": {"type": "number", "minimum": 0, "maximum": 1},
              "set_aside_reason": {"$ref": "common.json#/$defs/set_aside_reason"},
              "flags": {"type": "array", "items": {"type": "string"}},
              "burst_id": {"type": ["string", "null"]}
            }
          },
          "sentiment_score": {"type": ["number", "null"], "description": "With a sealed snapshot_id: the score from the snapshot's classifier version, for hygiene replays; null otherwise or when unlabelled"},
          "kind": {"$ref": "common.json#/$defs/kind"},
          "lang": {"$ref": "common.json#/$defs/lang"},
          "published_at": {"$ref": "common.json#/$defs/myt_datetime"},
          "parent_id": {"type": ["string", "null"]},
          "parent_title": {"type": ["string", "null"]},
          "chunk_index": {"type": "integer", "minimum": 0},
          "text": {"type": "string"},
          "text_sha256": {"type": "string", "pattern": "^[0-9a-f]{64}$"},
          "author_hash": {"type": ["string", "null"], "pattern": "^[0-9a-f]{64}$"},
          "author_signals": {
            "type": "object", "additionalProperties": false,
            "required": ["account_age_days", "follower_bucket", "posts_per_day"],
            "properties": {
              "account_age_days": {"type": ["integer", "null"]},
              "follower_bucket": {"enum": ["lt_100", "100_999", "1k_10k", "10k_100k", "100k_plus", null]},
              "posts_per_day": {"type": ["number", "null"]}
            }
          },
          "engagement": {
            "type": "object", "additionalProperties": false, "required": ["likes", "replies", "shares"],
            "properties": {"likes": {"type": ["integer", "null"]}, "replies": {"type": ["integer", "null"]}, "shares": {"type": ["integer", "null"]}}
          },
          "is_owned": {"type": "boolean"}
        }
      },
      "quote_row": {
        "type": "object", "additionalProperties": false,
        "required": ["mention_id", "platform", "kind", "lang", "published_at", "text", "has_media", "is_owned", "in_snapshot", "retained", "set_aside_reason", "labelled"],
        "properties": {
          "mention_id": {"$ref": "common.json#/$defs/mention_id"},
          "platform": {"$ref": "common.json#/$defs/platform"},
          "kind": {"$ref": "common.json#/$defs/kind"},
          "lang": {"$ref": "common.json#/$defs/lang"},
          "published_at": {"$ref": "common.json#/$defs/myt_datetime"},
          "text": {"type": "string", "description": "Exactly as stored in psi.mentions.text"},
          "has_media": {"type": "boolean"},
          "is_owned": {"type": "boolean"},
          "in_snapshot": {"type": "boolean", "description": "In the snapshot's mention set and inside its period"},
          "retained": {"type": "boolean", "description": "Not set aside by the hygiene row the seal selects"},
          "set_aside_reason": {"$ref": "common.json#/$defs/set_aside_reason"},
          "labelled": {"type": "boolean", "description": "Has a row from the snapshot's classifier version"},
          "labels": {
            "type": ["object", "null"], "additionalProperties": false,
            "description": "The snapshot's classifier row; null when labelled is false. Present for the analyst, the critic and the console",
            "required": ["sentiment_label", "aspects", "stance_policy", "stance_govt", "emotion", "sarcasm"],
            "properties": {
              "sentiment_label": {"enum": ["negative", "neutral", "positive"]},
              "aspects": {"type": "array", "items": {"type": "object", "additionalProperties": false, "required": ["aspect", "sentiment_label"],
                          "properties": {"aspect": {"type": "string"}, "sentiment_label": {"enum": ["negative", "neutral", "positive"]}}}},
              "stance_policy": {"enum": ["support", "oppose", "mixed", "none"]},
              "stance_govt": {"enum": ["support", "oppose", "mixed", "none"]},
              "emotion": {"enum": ["anger", "worry", "relief", "approval", "mockery", "none"]},
              "sarcasm": {"type": "boolean"}
            }
          },
          "author_hash": {"type": ["string", "null"], "pattern": "^[0-9a-f]{64}$", "description": "Present for the analyst, the critic and the console; the critic uses it in code only"}
        }
      }
    }
  }
}
```

| Item | Contract |
| --- | --- |
| Limits | `page_size` 1–1,000 (default 500); `mention_ids` at most 200; period span at most 62 days (a calendar month plus its trailing 28 days); timeout 30 seconds |
| Order | `published_at`, then `mention_id` |
| Versions | Each row is the newest version of the mention loaded by the read (or by the snapshot's `ingest_hwm` when `snapshot_id` is given) |
| Specific errors | `SNAPSHOT_NOT_SEALED` (view `quote` on a frozen snapshot); `PERMISSION_DENIED` (view not granted, or `quote` for the console's admin role); `INVALID_ARGUMENT` (view `quote` without `mention_ids` or `snapshot_id`); `DATA_EXPIRED` (the period's partitions have expired under the retention period; not retryable) |
| Idempotency | Read only |

The A2A skills `score_mentions` and `classify_batch` name a "mention id range"; on this tool it is `filters.loaded_window`, the load-time window of one daily cut or one catch-up.

### `run_metric`

Runs one named metric over one sealed snapshot and returns the figure with everything needed to recompute it.

```json
{
  "name": "run_metric",
  "inputSchema": {
    "type": "object", "additionalProperties": false,
    "required": ["name", "params"],
    "properties": {
      "name": {"enum": ["mention_count", "set_aside_share", "net_sentiment_weighted", "net_sentiment_unweighted",
                        "net_sentiment_range", "sentiment_label_share", "aspect_share", "aspect_sentiment",
                        "platform_split", "language_split", "stance_distribution", "emotion_distribution",
                        "owned_reactions", "low_volume_flag", "period_change", "sentiment_series",
                        "spike_detection", "theme_clusters", "coverage_summary"]},
      "params": {
        "type": "object", "maxProperties": 8,
        "additionalProperties": {"type": ["string", "number", "boolean", "null"]},
        "description": "Flat parameters, validated against the metric's own schema in the catalogue"
      },
      "snapshot_id": {"$ref": "common.json#/$defs/snapshot_id",
                      "description": "Optional. Defaults to the snapshot of _meta.run_id. Another sealed snapshot of the same watch may be named, for example by a daily caller reading the previous run's baseline."}
    }
  },
  "outputSchema": {
    "type": "object", "additionalProperties": false,
    "required": ["metric", "metric_version", "metric_library_version", "snapshot_id", "params", "result", "computed_at"],
    "properties": {
      "metric": {"type": "string"},
      "metric_version": {"type": "string", "description": "Version of this metric fixed by the snapshot's metric library version"},
      "metric_library_version": {"type": "string"},
      "snapshot_id": {"$ref": "common.json#/$defs/snapshot_id"},
      "params": {"type": "object", "additionalProperties": {"type": ["string", "number", "boolean", "null"]},
                 "description": "Normalised: every declared parameter present, null meaning all"},
      "result": {"type": "object", "description": "Shape per metric, in the catalogue; each shape has its own schema with additionalProperties false"},
      "computed_at": {"$ref": "common.json#/$defs/instant"}
    }
  }
}
```

| Item | Contract |
| --- | --- |
| `metric_version` | The caller never chooses a version. The server reads `metric_library_version` from the snapshot and runs the metric's SQL and post-processing from that library version; old versions are kept, so an old snapshot recomputes with its own code. Both versions are returned, and the analyst copies `metric`, `metric_version`, normalised `params` and `snapshot_id` into each findings-pack figure. |
| Recomputation | The critic calls `run_metric` with the figure's `metric` and `params` under the same `run_id` and compares at the precision the draft shows. Normalised `params` make the call exact: an omitted parameter and an explicit `null` are the same call. |
| Integrity | Before the first metric on a snapshot, the server recomputes `mention_set_fingerprint` and `counts` and compares them with the `snapshots` row; the check is cached per snapshot for one hour. A difference returns `SNAPSHOT_MISMATCH`, never a different number ([Data model](04-data-model.md#what-makes-the-recomputation-exact)). |
| Side effects | None, except `theme_clusters`, which records its assignment under the run as [System design](02-system-design.md#named-metrics) describes; a repeat with the same parameters reads the recorded assignment and returns the same clusters. |
| Limits | Timeout 60 seconds; 300 seconds for `net_sentiment_range` and `theme_clusters` |
| Specific errors | `SNAPSHOT_NOT_SEALED`; `SNAPSHOT_MISMATCH` (`details.which` = `fingerprint` or `counts`); `DATA_EXPIRED` (rows behind the snapshot have expired; the approved report keeps its findings pack); `INVALID_ARGUMENT` (unknown or ill-typed parameter, `details.param`); `PERMISSION_DENIED` (metric outside the caller's subset); `NOT_FOUND` (named snapshot does not exist or is another watch's) |
| Idempotency | Deterministic: the same snapshot, metric and parameters give the same result, including the seeded range and clusters |

Because `run_metric` reads only sealed snapshots, hygiene and the classifier use it only against the previous sealed snapshot of their watch (for example a trailing volume baseline); their daily work reads base rows through `query_mentions`.

### `get_snapshot`

```json
{
  "name": "get_snapshot",
  "inputSchema": {
    "type": "object", "additionalProperties": false, "required": ["run_id"],
    "properties": {"run_id": {"$ref": "common.json#/$defs/report_run_id",
                              "description": "The run in _meta, or another report run of the same watch"}}
  },
  "outputSchema": {
    "type": "object", "additionalProperties": false,
    "required": ["snapshot_id", "run_id", "watch_id", "state", "cadence", "period", "series_start", "ingest_hwm",
                 "sealed_at", "pins", "previous_run_id", "previous_snapshot_id", "counts", "mention_set_fingerprint", "completeness"],
    "properties": {
      "snapshot_id": {"$ref": "common.json#/$defs/snapshot_id"},
      "run_id": {"$ref": "common.json#/$defs/report_run_id"},
      "watch_id": {"$ref": "common.json#/$defs/watch_id"},
      "state": {"enum": ["frozen", "sealed"]},
      "cadence": {"enum": ["weekly", "monthly"]},
      "period": {"$ref": "common.json#/$defs/period"},
      "series_start": {"$ref": "common.json#/$defs/myt_datetime"},
      "ingest_hwm": {"$ref": "common.json#/$defs/instant"},
      "sealed_at": {"type": ["string", "null"], "format": "date-time"},
      "pins": {"$ref": "#/$defs/pins"},
      "previous_run_id": {"type": ["string", "null"]},
      "previous_snapshot_id": {"type": ["string", "null"]},
      "counts": {"type": ["object", "null"], "additionalProperties": false,
                 "required": ["in_period", "retained", "labelled", "unlabelled"],
                 "properties": {"in_period": {"type": "integer"}, "retained": {"type": "integer"},
                                "labelled": {"type": "integer"}, "unlabelled": {"type": "integer"}}},
      "mention_set_fingerprint": {"type": ["string", "null"], "description": "INT64 as a decimal string"},
      "completeness": {"$ref": "#/$defs/completeness"}
    },
    "$defs": {
      "pins": {
        "type": "object", "additionalProperties": false,
        "required": ["watch_config_version", "model_version", "prompt_version", "gate_langs", "hygiene_version",
                     "embedding_model", "metric_library_version", "policy_kb_as_of", "watch_memory_version", "agent_prompt_versions"],
        "properties": {
          "watch_config_version": {"type": "integer", "minimum": 1},
          "model_version": {"type": "string"},
          "prompt_version": {"type": "string"},
          "gate_langs": {"type": "array", "items": {"$ref": "common.json#/$defs/lang"}},
          "hygiene_version": {"type": "string"},
          "embedding_model": {"type": "string"},
          "metric_library_version": {"type": "string"},
          "policy_kb_as_of": {"$ref": "common.json#/$defs/instant"},
          "watch_memory_version": {"type": "integer", "minimum": 0},
          "agent_prompt_versions": {"type": "object", "additionalProperties": false,
                                    "required": ["analyst", "writer", "critic", "cluster_namer"],
                                    "properties": {"analyst": {"type": "string"}, "writer": {"type": "string"},
                                                   "critic": {"type": "string"}, "cluster_namer": {"type": "string"}}}
        }
      },
      "completeness": {
        "type": "object", "additionalProperties": false, "required": ["source_days", "gaps"],
        "properties": {
          "source_days": {"type": "array", "items": {
            "type": "object", "additionalProperties": false,
            "required": ["source", "day", "mentions", "trailing_median", "status"],
            "properties": {
              "source": {"$ref": "common.json#/$defs/source"},
              "day": {"$ref": "common.json#/$defs/myt_date"},
              "mentions": {"type": "integer"},
              "trailing_median": {"type": ["number", "null"]},
              "status": {"enum": ["ok", "missing", "low", "paused"]}}}},
          "gaps": {"type": "array", "items": {
            "type": "object", "additionalProperties": false, "required": ["source", "day", "kind"],
            "properties": {"source": {"type": "string"}, "day": {"$ref": "common.json#/$defs/myt_date"},
                           "kind": {"enum": ["missing", "partial", "paused", "unlabelled"]}}}}
        }
      }
    }
  }
}
```

A frozen snapshot returns its pins from the `frozen` row's `detail` with `sealed_at`, `counts` and `mention_set_fingerprint` null; nothing should read figures from it until `state` is `sealed`. Timeout 10 seconds. Specific errors: `NOT_FOUND` (run not frozen yet), `PERMISSION_DENIED` (another watch's run). Read only.

### `freeze_snapshot`

Called by the orchestrator at 07:00 MYT, after the normaliser has committed every raw object written before the freeze. It fixes `ingest_hwm` and the pins and returns the completeness check, so the catch-up and the editor's notice can start at once.

```json
{
  "name": "freeze_snapshot",
  "inputSchema": {
    "type": "object", "additionalProperties": false,
    "required": ["run_id", "watch", "period", "pins"],
    "properties": {
      "run_id": {"$ref": "common.json#/$defs/report_run_id"},
      "watch": {"$ref": "common.json#/$defs/watch_id"},
      "period": {"$ref": "common.json#/$defs/period"},
      "pins": {
        "type": "object", "additionalProperties": false,
        "required": ["watch_config_version", "model_version", "prompt_version", "gate_langs", "hygiene_version",
                     "embedding_model", "watch_memory_version", "agent_prompt_versions"],
        "properties": {
          "watch_config_version": {"type": "integer", "minimum": 1},
          "model_version": {"type": "string"},
          "prompt_version": {"type": "string"},
          "gate_langs": {"type": "array", "items": {"$ref": "common.json#/$defs/lang"}, "uniqueItems": true},
          "hygiene_version": {"type": "string"},
          "embedding_model": {"type": "string"},
          "watch_memory_version": {"type": "integer", "minimum": 0},
          "agent_prompt_versions": {"type": "object", "additionalProperties": {"type": "string"}}
        }
      },
      "paused_days": {"type": "array", "items": {"$ref": "common.json#/$defs/myt_date"}, "uniqueItems": true}
    }
  },
  "outputSchema": {
    "type": "object", "additionalProperties": false,
    "required": ["state", "snapshot_id", "attempt", "reused", "ingest_hwm", "pins", "previous_run_id",
                 "previous_snapshot_id", "completeness", "catchup"],
    "properties": {
      "state": {"enum": ["frozen", "sealed"]},
      "snapshot_id": {"$ref": "common.json#/$defs/snapshot_id"},
      "attempt": {"type": "integer", "minimum": 1},
      "reused": {"type": "boolean", "description": "True when an earlier freeze of this run was returned unchanged"},
      "ingest_hwm": {"$ref": "common.json#/$defs/instant"},
      "pins": {"type": "object", "description": "The pins as recorded, adding metric_library_version and policy_kb_as_of set by the server; same shape as get_snapshot pins"},
      "previous_run_id": {"type": ["string", "null"]},
      "previous_snapshot_id": {"type": ["string", "null"]},
      "completeness": {"type": "object", "description": "Same shape as get_snapshot completeness"},
      "catchup": {
        "type": "object", "additionalProperties": false,
        "required": ["unscored", "unlabelled_retained", "loaded_window"],
        "properties": {
          "unscored": {"type": "integer", "description": "Mentions in the set with no hygiene row of the pinned hygiene_version"},
          "unlabelled_retained": {"type": "integer", "description": "Retained mentions with no row from the pinned classifier version"},
          "loaded_window": {"type": "object", "additionalProperties": false, "required": ["after", "until"],
                            "properties": {"after": {"$ref": "common.json#/$defs/instant"}, "until": {"$ref": "common.json#/$defs/instant"}}}
        }
      }
    }
  }
}
```

| Item | Contract |
| --- | --- |
| Server-set pins | `ingest_hwm` and `policy_kb_as_of` (both the freeze instant), `metric_library_version` (the library the server runs), the previous approved run and its snapshot (newest `approved` run of the watch ending at or before this period's start) |
| Checks | `run_id` must derive the given `watch` and `period` (cadence and period start from the id; end one week or one calendar month later); `watch_config_version` must exist in `psi.watch_configs` for the watch |
| Completeness | Per source and MYT day: mentions loaded by `ingest_hwm`, the trailing 28-day median, and a status: `missing`, `low` (below a quarter of the median, a warning for the platform engineer), `paused` (from `paused_days`) or `ok` ([System design](02-system-design.md#2-completeness-check-and-catch-up)). This is the completeness step that the report-day sequence in [Architecture](03-architecture.md#report-day-run) shows after the freeze. |
| Writes | One `runs` row with `state = 'frozen'`, every pin in `detail` |
| Limits | Timeout 120 seconds |
| Specific errors | `RUN_ID_MISMATCH`; `NOT_FOUND` (config version); `FAILED_PRECONDITION` (the run has no `opened` row for the current attempt) |
| Idempotency | Keyed by `run_id`: a second call returns the recorded freeze (`reused: true`), or the sealed snapshot with `state: sealed`. A re-run therefore reuses `ingest_hwm` and every pin ([Data model](04-data-model.md#re-runs)). |

### `seal_snapshot`

Called once every task writing rows for the period has completed: catch-up labelling and the period-wide hygiene pass.

```json
{
  "name": "seal_snapshot",
  "inputSchema": {
    "type": "object", "additionalProperties": false, "required": ["run_id"],
    "properties": {"run_id": {"$ref": "common.json#/$defs/report_run_id"}}
  },
  "outputSchema": {
    "type": "object", "additionalProperties": false,
    "required": ["snapshot_id", "sealed_at", "reused", "counts", "mention_set_fingerprint", "completeness", "daily_aggregate_rows"],
    "properties": {
      "snapshot_id": {"$ref": "common.json#/$defs/snapshot_id"},
      "sealed_at": {"$ref": "common.json#/$defs/instant"},
      "reused": {"type": "boolean"},
      "counts": {"type": "object", "additionalProperties": false,
                 "required": ["in_period", "retained", "labelled", "unlabelled"],
                 "properties": {"in_period": {"type": "integer"}, "retained": {"type": "integer"},
                                "labelled": {"type": "integer"}, "unlabelled": {"type": "integer"}}},
      "mention_set_fingerprint": {"type": "string"},
      "completeness": {"type": "object", "description": "Final completeness, adding unlabelled gaps; same shape as get_snapshot completeness"},
      "daily_aggregate_rows": {"type": "integer"}
    }
  }
}
```

The seal writes the `snapshots` row, the `daily_aggregates` rows for the period and the trailing 28 days, and a `runs` row with `state = 'sealed'`, in that order; a retry after a partial seal completes the missing writes and returns the same `sealed_at`. Timeout 600 seconds. Specific errors: `FAILED_PRECONDITION` with `details.reason` = `not_frozen`. Idempotent by `run_id`.

### `record_run_state`

Records every run state that freezing and sealing do not: `opened`, `analysing`, `drafting`, `checking`, `editor_review`, `approved` and `failed` ([Data model](04-data-model.md#runs)).

```json
{
  "name": "record_run_state",
  "inputSchema": {
    "type": "object", "additionalProperties": false,
    "required": ["run_id", "state", "workflow_execution", "step_id"],
    "properties": {
      "run_id": {"$ref": "common.json#/$defs/report_run_id"},
      "state": {"enum": ["opened", "analysing", "drafting", "checking", "editor_review", "approved", "failed"]},
      "workflow_execution": {"type": "string", "maxLength": 200},
      "step_id": {"type": "string", "maxLength": 200, "description": "Cloud Workflows step execution; the idempotency key with run_id, attempt and state"},
      "detail": {
        "type": "object", "maxProperties": 20,
        "additionalProperties": {"type": ["string", "integer", "boolean", "null", "array"]},
        "description": "Ids, versions and counts only, for example draft version_no or a failure code. Never comment text."
      }
    }
  },
  "outputSchema": {
    "type": "object", "additionalProperties": false,
    "required": ["run_id", "attempt", "state", "event_at", "reused"],
    "properties": {
      "run_id": {"$ref": "common.json#/$defs/report_run_id"},
      "attempt": {"type": "integer", "minimum": 1},
      "state": {"type": "string"},
      "event_at": {"$ref": "common.json#/$defs/instant"},
      "reused": {"type": "boolean"}
    }
  }
}
```

`opened` starts an attempt: 1 for a new run, one more than the newest attempt for a re-run from the same snapshot. The server derives watch, cadence and period from `run_id`. Nothing may follow `approved`, because an approved report is never re-run; `failed` may follow any state. Daily executions and watch drafts write no `runs` rows. Timeout 10 seconds. Specific errors: `FAILED_PRECONDITION` with `details.reason` = `after_approved` or `no_open_attempt`.

### `write_classifications`

Merges one request's validated results from `psi_staging.classifier_results` into `psi.classifications`, one insert-only `MERGE` per request ([Data model](04-data-model.md#classifications)). The classifier validates first; the server checks again, so a defect in either cannot write a partial or malformed request.

```json
{
  "name": "write_classifications",
  "inputSchema": {
    "type": "object", "additionalProperties": false, "required": ["batch"],
    "properties": {
      "batch": {
        "type": "object", "additionalProperties": false,
        "required": ["watch", "request_id", "model_version", "prompt_version", "label_path", "item_count"],
        "properties": {
          "watch": {"$ref": "common.json#/$defs/watch_id"},
          "request_id": {"type": "string", "pattern": "^[^/\\s]+/[0-9]+$", "description": "<job_id>/<n>"},
          "model_version": {"type": "string"},
          "prompt_version": {"type": "string"},
          "label_path": {"enum": ["batch", "online"]},
          "item_count": {"type": "integer", "minimum": 1, "maximum": 50}
        }
      }
    }
  },
  "outputSchema": {
    "type": "object", "additionalProperties": false,
    "required": ["request_id", "rows_inserted", "rows_present", "committed_at", "table_version"],
    "properties": {
      "request_id": {"type": "string"},
      "rows_inserted": {"type": "integer", "minimum": 0, "maximum": 50},
      "rows_present": {"type": "integer", "minimum": 0, "maximum": 50, "description": "Rows already merged by an earlier call"},
      "committed_at": {"$ref": "common.json#/$defs/instant"},
      "table_version": {"type": "string", "description": "classifications@<model_version>/<prompt_version>@<committed_at>, returned in the classify_batch artifact"}
    }
  }
}
```

The server refuses the whole request, writing nothing, unless every check passes:

1. The staged rows for `request_id` number exactly `item_count`, their `item_index` values are 1 to `item_count` once each, and their `mention_id` values are distinct.
2. Every row carries the batch's `watch`, `model_version`, `prompt_version` and `label_path`, and the `run_id` in `_meta`.
3. Every `mention_id` exists for the watch, is not a client post, and its `text_sha256` matches a stored version of the mention.
4. Enumerations hold canonical values; `sentiment_score` is in [−1, +1]; each `sentiment_label` equals the label derived from its score; every aspect is named in the watch's active config version, at most once per row.

| Item | Contract |
| --- | --- |
| Limits | One request per call, at most 50 rows; timeout 30 seconds |
| Specific errors | `NOT_FOUND` (`details.reason` = `not_staged`); `REQUEST_INVALID` (not retryable; `details.checks` lists the failed check numbers, `details.items` the failing `item_index` values, never text); `SNAPSHOT_SEALED` (an `online` catch-up request under a report `run_id` after the seal) |
| Idempotency | Keyed by `request_id`; the merge on (`mention_id`, `model_version`, `prompt_version`) means a repeat inserts nothing and reports `rows_present` |

### `write_hygiene`

Writes one hygiene pass's scores for up to 1,000 mentions.

```json
{
  "name": "write_hygiene",
  "inputSchema": {
    "type": "object", "additionalProperties": false, "required": ["batch"],
    "properties": {
      "batch": {
        "type": "object", "additionalProperties": false,
        "required": ["watch", "hygiene_version", "pass", "rows"],
        "properties": {
          "watch": {"$ref": "common.json#/$defs/watch_id"},
          "hygiene_version": {"type": "string"},
          "pass": {"enum": ["daily", "catchup", "period"]},
          "rows": {
            "type": "array", "minItems": 1, "maxItems": 1000,
            "items": {
              "type": "object", "additionalProperties": false,
              "required": ["mention_id", "published_at", "bot_score", "set_aside", "set_aside_reason", "flags", "burst_id"],
              "properties": {
                "mention_id": {"$ref": "common.json#/$defs/mention_id"},
                "published_at": {"$ref": "common.json#/$defs/myt_datetime"},
                "bot_score": {"type": "number", "minimum": 0, "maximum": 1, "multipleOf": 0.001},
                "set_aside": {"type": "boolean"},
                "set_aside_reason": {"$ref": "common.json#/$defs/set_aside_reason"},
                "flags": {"type": "array", "uniqueItems": true,
                          "items": {"enum": ["new_account", "high_post_rate", "low_followers", "near_identical_text", "odd_hour_burst", "copy_paste_wave"]}},
                "burst_id": {"type": ["string", "null"], "pattern": "^b-[0-9a-f]{16}$",
                             "description": "Groups mentions of one coordinated burst; derived from a hash so a retry gives the same id; names no campaign and no account"}
              }
            }
          }
        }
      }
    }
  },
  "outputSchema": {
    "type": "object", "additionalProperties": false,
    "required": ["rows_inserted", "rows_present", "computed_at", "hygiene_version"],
    "properties": {
      "rows_inserted": {"type": "integer", "minimum": 0},
      "rows_present": {"type": "integer", "minimum": 0},
      "computed_at": {"$ref": "common.json#/$defs/instant"},
      "hygiene_version": {"type": "string"}
    }
  }
}
```

| Item | Contract |
| --- | --- |
| Row rules | `set_aside` is true exactly when `set_aside_reason` is not null; `bot_score` of 0.8 or more requires `set_aside`; reason `likely_bot` requires `bot_score` of 0.8 or more ([System design](02-system-design.md#hygiene-pre-filter)); `published_at` must equal the stored value (it routes the row to its partition) |
| Pass rules | `daily` under a daily `run_id`; `catchup` and `period` under a report `run_id`, refused with `SNAPSHOT_SEALED` after the seal |
| Limits | At most 1,000 rows per call; timeout 30 seconds |
| Specific errors | `REQUEST_INVALID` (`details.rows` lists failing row positions and the rule broken); `NOT_FOUND` (a `mention_id` not in the watch) |
| Idempotency | Insert-only merge keyed on (`watch_id`, `mention_id`, `hygiene_version`, `pass`, `run_id`): a repeat inserts nothing |

## Named metric catalogue

`run_metric` offers exactly 19 named metrics. Methods, populations and the net sentiment formula are defined in [System design](02-system-design.md#named-metrics); this table fixes each metric's parameters and result fields.

All parameters are optional unless marked required. The common filters are `platform` (a platform value), `lang` (a language code), `aspect` (restricts the population to mentions that name the aspect, using each mention's overall score) and `day` (an MYT date in the period). Every parameter value is a string, number, boolean or null, so a figure's `params` fit the findings pack schema. Values are JSON numbers computed in `NUMERIC`; shares are in [0, 1]; scores in [−1, +1].

| Metric | Parameters | Result fields |
| --- | --- | --- |
| `mention_count` | `platform`, `lang`, `aspect`, `day` | `count` |
| `set_aside_share` | `platform` | `all_mentions`; `set_aside` {`count`, `share`}; `by_reason` {`duplicate`, `likely_bot`, `off_topic`}, each {`count`, `share`}; `unlabelled` {`count`, `share`} |
| `net_sentiment_weighted` | `platform`, `lang`, `aspect`, `day` | `value`, `n` |
| `net_sentiment_unweighted` | `platform`, `lang`, `aspect`, `day` | `value`, `n` |
| `net_sentiment_range` | The filters of the figure it qualifies | `low`, `high`, `resamples` (2,000), `n` |
| `sentiment_label_share` | `platform`, `lang`, `aspect`, `day` | `weighted` and `unweighted`, each {`negative`, `neutral`, `positive`}; `dominant` (label with the largest weighted share) |
| `aspect_share` | `platform`, `lang` | `aspects` {`<aspect>`: {`count`, `share`, `low_volume`}} |
| `aspect_sentiment` | `aspect` (required), `platform`, `lang` | `weighted`, `unweighted`, `n`, `low_volume` |
| `platform_split` | None | `platforms` {`<platform>`: {`count`, `weighted`, `unweighted`, `low_volume`}} |
| `language_split` | None | `languages` {`<lang>`: {`count`, `share`, `weighted`, `unweighted`, `gate_passed`, `low_volume`}}; sentiment null where the gate was not passed |
| `stance_distribution` | `target` (required: `policy` or `govt`), `aspect` | `shares` {`support`, `oppose`, `mixed`, `none`}, `n` |
| `emotion_distribution` | `aspect` | `shares` {`anger`, `worry`, `relief`, `approval`, `mockery`, `none`}, `n` |
| `owned_reactions` | None | `posts`; `reactions` {`like`, `love`, `haha`, `angry`, `sad`}, each {`count`, `share`}; `comments` {`n`, `weighted`, `unweighted`} |
| `low_volume_flag` | `cut` (required: `aspect`, `platform` or `lang`), `value` (required) | `low_volume` (fewer than 200 mentions), `n` |
| `period_change` | `metric` (required), `field` (required, path in that metric's result), plus that metric's own parameters | `current`, `previous`, `difference`, `comparability` (`comparable`, `not_comparable`, `no_previous_period`), `previous_snapshot_id` |
| `sentiment_series` | `granularity` (`day`, or `week` on monthly runs), `aspect` | `steps` [{`start`, `in_period`, `count`, `weighted`}] from `series_start` to the period end |
| `spike_detection` | `series` (required: `volume` or `net_sentiment`), `aspect` | `status` (`ok` or `insufficient_history`), `history_days`, `spikes` [{`day`, `value`, `median`, `score`, `n`}] |
| `theme_clusters` | `aspect` | `algorithm_version`, `clusters` (at most 40) [{`cluster_id`, `size`, `share`, `central_mention_ids` (up to 10, for naming), `previous_cluster_id`, `previous_similarity`}] |
| `coverage_summary` | None | `platforms` {`<platform>`: {`count`}}; `news` {`articles`, `chunks`}; `languages` {`<lang>`: {`count`, `share`}}; `set_aside`; `unlabelled`; `gaps` [{`source`, `day`, `kind`}]; `versions` {`watch_config_version`, `model_version`, `prompt_version`, `hygiene_version`, `metric_library_version`, `gate_langs`} |

A findings-pack figure names one value inside a result through its `field` path, for example `value` or `platforms.facebook.count` ([Data model](04-data-model.md#findings-pack)). The fixed settings (2,000 resamples, percentiles 2.5 and 97.5, the 3.5 spike threshold, 14 days of minimum history, the 200-mention low-volume line, at most 40 clusters) live in the metric library, so changing any of them is a new metric library version.

Caller subsets: the orchestrator may run `mention_count`, `set_aside_share` and `coverage_summary` only, for the run record and the editor's notice; every other granted caller may run all 19.

## `retrieval` server

`mcp-retrieval` finds evidence and few-shot examples; it never counts ([ADR 0005](adr/0005-rag-never-counts.md)). Query embedding and reranking run in `retrieval-models`, which only this server may call.

| Tool | Callers | Purpose | Side effects |
| --- | --- | --- | --- |
| `search_mentions(text, watch, period, aspect, k)` | Analyst, critic | Evidence and quote candidates from retained mentions | None |
| `search_policy(text, watch)` | Analyst, writer, critic | Policy clauses as known at a given time | None |
| `search_reports(text, watch)` | Analyst, writer, critic | Sections of earlier approved reports | None |
| `search_examples(mention_ids, watch, k)` | Classifier | The nearest few-shot examples for one request | None |

The three text searches share one pipeline ([RAG and context](06-rag-and-context.md)):

1. **Embed the query** with multilingual-e5-large and the `query:` prefix; the text is cut at the model's 512-token input limit ([multilingual-e5-large][e5]).
2. **Filter by metadata**: watch, period, language, platform, aspect; for mentions also `bot_score` below 0.5 and not set aside. The caller cannot loosen these.
3. **Hybrid search**: PostgreSQL full-text ranking with `ts_rank_cd` and pgvector similarity, merged by reciprocal rank fusion into the top 50.
4. **Rerank** the 50 with bge-reranker-v2-m3 ([bge-reranker-v2-m3][bge]). A reranker failure fails the call with `RERANKER_UNAVAILABLE`; there is no fallback to unreranked results.
5. **Spread authors** (mentions only): walk the reranked list in order and skip any result whose `author_hash` already has two results, until `k` are kept. The hash is used inside the server and never returned.

One search uses one `embedding_model`; rows from other model versions are never mixed. Report-crew callers pass the snapshot's `embedding_model`; when it is omitted the server uses the current one.

### `search_mentions`

```json
{
  "name": "search_mentions",
  "inputSchema": {
    "type": "object", "additionalProperties": false,
    "required": ["text", "watch", "period"],
    "properties": {
      "text": {"type": "string", "minLength": 1, "maxLength": 2000},
      "watch": {"$ref": "common.json#/$defs/watch_id"},
      "period": {"$ref": "common.json#/$defs/period"},
      "aspect": {"oneOf": [{"$ref": "common.json#/$defs/aspect"}, {"type": "null"}]},
      "k": {"type": "integer", "minimum": 1, "maximum": 10, "default": 10},
      "platform": {"$ref": "common.json#/$defs/platform"},
      "lang": {"$ref": "common.json#/$defs/lang"},
      "embedding_model": {"type": "string"}
    }
  },
  "outputSchema": {
    "type": "object", "additionalProperties": false,
    "required": ["embedding_model", "reranker", "candidates", "skipped_by_author_cap", "results"],
    "properties": {
      "embedding_model": {"type": "string"},
      "reranker": {"type": "string", "description": "Reranker model name and image digest"},
      "candidates": {"type": "integer", "minimum": 0, "maximum": 50},
      "skipped_by_author_cap": {"type": "integer", "minimum": 0},
      "results": {"type": "array", "maxItems": 10, "items": {
        "type": "object", "additionalProperties": false,
        "required": ["rank", "mention_id", "platform", "lang", "published_at", "aspects", "text", "rerank_score"],
        "properties": {
          "rank": {"type": "integer", "minimum": 1},
          "mention_id": {"$ref": "common.json#/$defs/mention_id"},
          "platform": {"$ref": "common.json#/$defs/platform"},
          "lang": {"$ref": "common.json#/$defs/lang"},
          "published_at": {"$ref": "common.json#/$defs/myt_datetime"},
          "aspects": {"type": "array", "items": {"$ref": "common.json#/$defs/aspect"}},
          "text": {"type": "string"},
          "rerank_score": {"type": "number"}
        }}}
    }
  }
}
```

The vector store's filter metadata is a refreshed copy, not a snapshot read, so results are candidates only: every quote must then resolve through `query_mentions` (view `quote`) to a retained mention in the sealed snapshot before it enters a findings pack ([Data model](04-data-model.md#five-stores-one-job-each)). The query text is audited as its SHA-256 and length, because it may echo a comment. Limits: `k` at most 10, 50 candidates, period span at most 62 days, timeout 20 seconds. Specific errors: `RERANKER_UNAVAILABLE` (retryable), `EMBEDDING_MODEL_UNKNOWN` (no rows for that model in the watch).

### `search_policy`

```json
{
  "name": "search_policy",
  "inputSchema": {
    "type": "object", "additionalProperties": false, "required": ["text", "watch"],
    "properties": {
      "text": {"type": "string", "minLength": 1, "maxLength": 2000},
      "watch": {"$ref": "common.json#/$defs/watch_id"},
      "as_of": {"$ref": "common.json#/$defs/instant", "description": "The snapshot's policy_kb_as_of; default now"},
      "k": {"type": "integer", "minimum": 1, "maximum": 10, "default": 5},
      "embedding_model": {"type": "string"}
    }
  },
  "outputSchema": {
    "type": "object", "additionalProperties": false, "required": ["embedding_model", "as_of", "results"],
    "properties": {
      "embedding_model": {"type": "string"},
      "as_of": {"$ref": "common.json#/$defs/instant"},
      "results": {"type": "array", "maxItems": 10, "items": {
        "type": "object", "additionalProperties": false,
        "required": ["rank", "chunk_id", "doc_id", "doc_version", "section_ref", "effective_date", "source_name", "source_url", "lang", "text", "rerank_score"],
        "properties": {
          "rank": {"type": "integer", "minimum": 1},
          "chunk_id": {"type": "string"},
          "doc_id": {"type": "string"},
          "doc_version": {"type": "integer"},
          "section_ref": {"type": "string"},
          "effective_date": {"type": ["string", "null"], "format": "date"},
          "source_name": {"type": "string"},
          "source_url": {"type": "string"},
          "lang": {"$ref": "common.json#/$defs/lang"},
          "text": {"type": "string"},
          "rerank_score": {"type": "number"}
        }}}
    }
  }
}
```

Only chunks recorded at or before `as_of` and not superseded by then are eligible, so the critic checks claims against what was known at the freeze ([Data model](04-data-model.md#vectorspolicy_chunks)). `source_url` is the official source's address, not a mention's. Limits: `k` at most 10, timeout 20 seconds. Specific errors: `RERANKER_UNAVAILABLE`.

### `search_reports`

```json
{
  "name": "search_reports",
  "inputSchema": {
    "type": "object", "additionalProperties": false, "required": ["text", "watch"],
    "properties": {
      "text": {"type": "string", "minLength": 1, "maxLength": 2000},
      "watch": {"$ref": "common.json#/$defs/watch_id"},
      "before": {"$ref": "common.json#/$defs/myt_datetime", "description": "Only reports whose period ends at or before this; report-crew callers pass their period start"},
      "k": {"type": "integer", "minimum": 1, "maximum": 10, "default": 5},
      "embedding_model": {"type": "string"}
    }
  },
  "outputSchema": {
    "type": "object", "additionalProperties": false, "required": ["embedding_model", "results"],
    "properties": {
      "embedding_model": {"type": "string"},
      "results": {"type": "array", "maxItems": 10, "items": {
        "type": "object", "additionalProperties": false,
        "required": ["rank", "report_id", "version_no", "section_key", "period", "text", "rerank_score"],
        "properties": {
          "rank": {"type": "integer", "minimum": 1},
          "report_id": {"$ref": "common.json#/$defs/report_id"},
          "version_no": {"type": "integer", "minimum": 1},
          "section_key": {"type": "string"},
          "period": {"$ref": "common.json#/$defs/period"},
          "text": {"type": "string"},
          "rerank_score": {"type": "number"}
        }}}
    }
  }
}
```

Only approved versions are indexed, one row per template section. Limits: `k` at most 10, timeout 20 seconds. Specific errors: `RERANKER_UNAVAILABLE`.

### `search_examples`

Returns the nearest few-shot examples for one classifier request. The query is the mean of the stored embeddings of the request's mentions, so no comment text crosses the call.

```json
{
  "name": "search_examples",
  "inputSchema": {
    "type": "object", "additionalProperties": false, "required": ["mention_ids", "watch"],
    "properties": {
      "mention_ids": {"type": "array", "items": {"$ref": "common.json#/$defs/mention_id"}, "minItems": 1, "maxItems": 50, "uniqueItems": true},
      "watch": {"$ref": "common.json#/$defs/watch_id"},
      "k": {"type": "integer", "minimum": 1, "maximum": 30, "default": 30},
      "embedding_model": {"type": "string"}
    }
  },
  "outputSchema": {
    "type": "object", "additionalProperties": false, "required": ["embedding_model", "examples"],
    "properties": {
      "embedding_model": {"type": "string"},
      "examples": {"type": "array", "maxItems": 30, "items": {
        "type": "object", "additionalProperties": false,
        "required": ["gold_item_id", "lang", "aspects", "example_text", "label", "guideline_version", "distance"],
        "properties": {
          "gold_item_id": {"type": "string", "pattern": "^g-"},
          "lang": {"$ref": "common.json#/$defs/lang"},
          "aspects": {"type": "array", "items": {"$ref": "common.json#/$defs/aspect"}},
          "example_text": {"type": "string"},
          "label": {
            "type": "object", "additionalProperties": false,
            "required": ["sentiment_score", "sentiment_label", "aspects", "stance_policy", "stance_govt", "emotion", "sarcasm"],
            "properties": {
              "sentiment_score": {"type": "number", "minimum": -1, "maximum": 1, "description": "The adjudicated anchor, or the mean of two anchors with the same label"},
              "sentiment_label": {"$ref": "common.json#/$defs/sentiment_label"},
              "aspects": {"type": "array", "items": {"type": "object", "additionalProperties": false,
                          "required": ["aspect", "sentiment_score", "sentiment_label"],
                          "properties": {"aspect": {"$ref": "common.json#/$defs/aspect"},
                                         "sentiment_score": {"type": "number", "minimum": -1, "maximum": 1},
                                         "sentiment_label": {"$ref": "common.json#/$defs/sentiment_label"}}}},
              "stance_policy": {"$ref": "common.json#/$defs/stance"},
              "stance_govt": {"$ref": "common.json#/$defs/stance"},
              "emotion": {"$ref": "common.json#/$defs/emotion"},
              "sarcasm": {"type": "boolean"}
            }
          },
          "guideline_version": {"type": "string"},
          "distance": {"type": "number", "description": "Cosine distance to the request's mean embedding"}
        }}}
    }
  }
}
```

| Item | Contract |
| --- | --- |
| Source | `vectors.gold_examples` only, which can hold only few-shot pool items by its foreign key; held-out items are never eligible ([Data model](04-data-model.md#vectorsgold_examples)) |
| Scope | Examples of the same watch; ordered by cosine distance, ties by `gold_item_id`. The pool for one watch is small (the 1,000-item pool at launch), so the server computes exact distances and a repeated request gets the same examples. |
| Limits | 1 to 50 `mention_ids`; `k` at most 30 (the classifier asks for 30); timeout 10 seconds |
| Specific errors | `MISSING_EMBEDDING` (`details.mention_ids` lists mentions with no vector for the model; the classifier embeds first, so this signals an out-of-order daily step) |
| Idempotency | Read only; deterministic |

## `policy-kb` server

`mcp-policy-kb` states what the watch is and what is officially true, as of a given time.

| Tool | Callers | Purpose | Side effects |
| --- | --- | --- | --- |
| `get_policy(watch)` | Watch builder, hygiene, classifier, analyst, writer, critic | Approved watch config, aspect definitions, policy summary, watch memory, and the policy text when it is small enough to go in whole | None |
| `get_events(watch, from, to)` | Watch builder, analyst, writer, critic | Dated policy events in a date range, as known at a given time | None |

### `get_policy`

Aspect definitions and the one-page policy summary are part of the approved watch config: they are drafted with the watch, approved by the editor, and versioned with `config_version`, so a snapshot that pins a config version also pins them.

```json
{
  "name": "get_policy",
  "inputSchema": {
    "type": "object", "additionalProperties": false, "required": ["watch"],
    "properties": {
      "watch": {"$ref": "common.json#/$defs/watch_id"},
      "config_version": {"type": "integer", "minimum": 1, "description": "Default: the active version. Report-crew callers pass the snapshot's pin."},
      "memory_version": {"type": "integer", "minimum": 0, "description": "Default: current. Report-crew callers pass the snapshot's pin; the classifier passes the version in its prompt bundle."},
      "as_of": {"$ref": "common.json#/$defs/instant", "description": "Policy KB cut-off for the corpus size and full text; default now"},
      "include_full_text": {"type": "boolean", "default": false},
      "include_draft": {"type": "boolean", "default": false, "description": "Watch builder only"}
    }
  },
  "outputSchema": {
    "type": "object", "additionalProperties": false,
    "required": ["watch_id", "state", "config", "aspect_definitions", "policy_summary", "policy_corpus", "full_text", "watch_memory", "draft"],
    "properties": {
      "watch_id": {"$ref": "common.json#/$defs/watch_id"},
      "state": {"enum": ["draft", "active", "paused", "retired"]},
      "config": {
        "type": ["object", "null"], "additionalProperties": false,
        "required": ["config_version", "cadence", "languages", "aspects", "keywords", "meltwater_search_id",
                     "boolean_query", "owned_posts_tag", "report_template", "effective_from"],
        "properties": {
          "config_version": {"type": "integer", "minimum": 1},
          "cadence": {"enum": ["weekly", "monthly"]},
          "languages": {"type": "array", "items": {"$ref": "common.json#/$defs/lang"}},
          "aspects": {"type": "array", "items": {"$ref": "common.json#/$defs/aspect"}, "description": "Order fixes the classifier codes a1..aN"},
          "keywords": {"type": "object", "additionalProperties": {"type": "array", "items": {"type": "string"}}},
          "meltwater_search_id": {"type": "string"},
          "boolean_query": {"type": "string"},
          "owned_posts_tag": {"type": "string"},
          "report_template": {"type": "string"},
          "effective_from": {"$ref": "common.json#/$defs/myt_date"}
        }
      },
      "aspect_definitions": {"type": "array", "items": {
        "type": "object", "additionalProperties": false, "required": ["aspect", "code", "definition"],
        "properties": {"aspect": {"$ref": "common.json#/$defs/aspect"},
                       "code": {"type": "string", "pattern": "^a[1-9][0-9]?$"},
                       "definition": {"type": "string", "maxLength": 1000}}}},
      "policy_summary": {"type": ["string", "null"], "maxLength": 6000},
      "policy_corpus": {
        "type": "object", "additionalProperties": false, "required": ["tokens", "whole_text_eligible", "as_of"],
        "properties": {"tokens": {"type": "integer"},
                       "whole_text_eligible": {"type": "boolean", "description": "True while the corpus is under 50,000 tokens"},
                       "as_of": {"$ref": "common.json#/$defs/instant"}}
      },
      "full_text": {"type": ["array", "null"], "items": {
        "type": "object", "additionalProperties": false, "required": ["chunk_id", "doc_id", "section_ref", "text"],
        "properties": {"chunk_id": {"type": "string"}, "doc_id": {"type": "string"},
                       "section_ref": {"type": "string"}, "text": {"type": "string"}}}},
      "omitted_sections": {"type": "array", "items": {"type": "object", "additionalProperties": false,
                           "required": ["doc_id", "section_ref"],
                           "properties": {"doc_id": {"type": "string"}, "section_ref": {"type": "string"}}},
                           "description": "Sections left out of full_text because the corpus is over the budget; empty otherwise"},
      "watch_memory": {
        "type": "object", "additionalProperties": false, "required": ["version", "entries"],
        "properties": {
          "version": {"type": "integer", "minimum": 0},
          "entries": {"type": "array", "items": {
            "type": "object", "additionalProperties": false, "required": ["entry_id", "kind", "body", "added_in_version"],
            "properties": {"entry_id": {"type": "integer"}, "kind": {"enum": ["decision", "standing_correction"]},
                           "body": {"type": "string"}, "added_in_version": {"type": "integer"}}}}
        }
      },
      "draft": {"type": ["object", "null"], "description": "ops.watches.draft_config, for the watch builder only"}
    }
  }
}
```

| Item | Contract |
| --- | --- |
| Reads | `psi.watch_configs` (approved versions only, read-only), `ops.watches` and `ops.watch_memory` (read-only), `policy` and `vectors.policy_chunks` |
| Full text | Returned only when `include_full_text` is true; otherwise null. Under 50,000 tokens as of `as_of`, the whole corpus. At or over it, the newest documents first, in section order, up to 50,000 tokens, with every section left out listed in `omitted_sections`; callers that hold `search_policy` retrieve the rest by section instead ([RAG and context](06-rag-and-context.md)) |
| Watch memory | Entries with `added_in_version` at or below the requested version and not retired by then; bodies hold the editor's instructions, never a quote or `author_hash` |
| Draft watches | A watch in `draft` has `config` null until its first approval; the watch builder reads the admin's draft with `include_draft` |
| Limits | Timeout 10 seconds |
| Specific errors | `NOT_FOUND` (watch, config version or memory version); `PERMISSION_DENIED` (`include_draft` by any caller but the watch builder) |
| Idempotency | Read only |

### `get_events`

```json
{
  "name": "get_events",
  "inputSchema": {
    "type": "object", "additionalProperties": false, "required": ["watch", "from", "to"],
    "properties": {
      "watch": {"$ref": "common.json#/$defs/watch_id"},
      "from": {"$ref": "common.json#/$defs/myt_date", "description": "Inclusive"},
      "to": {"$ref": "common.json#/$defs/myt_date", "description": "Exclusive"},
      "as_of": {"$ref": "common.json#/$defs/instant", "description": "The snapshot's policy_kb_as_of; default now"},
      "kinds": {"type": "array", "uniqueItems": true,
                "items": {"enum": ["announcement", "price_change", "eligibility_change", "allowance_change", "rollout", "clarification", "other"]}}
    }
  },
  "outputSchema": {
    "type": "object", "additionalProperties": false, "required": ["as_of", "events", "truncated"],
    "properties": {
      "as_of": {"$ref": "common.json#/$defs/instant"},
      "truncated": {"type": "boolean"},
      "events": {"type": "array", "maxItems": 500, "items": {
        "type": "object", "additionalProperties": false,
        "required": ["event_id", "event_date", "effective_date", "kind", "title", "description", "source_name", "source_url", "chunk_id", "supersedes_event_id"],
        "properties": {
          "event_id": {"type": "string", "pattern": "^ev-"},
          "event_date": {"$ref": "common.json#/$defs/myt_date"},
          "effective_date": {"type": ["string", "null"], "format": "date"},
          "kind": {"type": "string"},
          "title": {"type": "string"},
          "description": {"type": "string"},
          "source_name": {"type": "string"},
          "source_url": {"type": "string"},
          "chunk_id": {"type": ["string", "null"]},
          "supersedes_event_id": {"type": ["string", "null"]}
        }}}
    }
  }
}
```

Returns events with `event_date` in [`from`, `to`), recorded at or before `as_of` and not superseded by then, ordered by `event_date` then `event_id` ([Data model](04-data-model.md#policypolicy_events)). The analyst asks for the spike day and the day before. Limits: range at most 366 days, at most 500 events (then `truncated`), timeout 10 seconds. Specific errors: `INVALID_ARGUMENT` (`to` not after `from`). Read only.

## `reports` server

`mcp-reports` keeps the writer's inputs (style guide, templates, findings pack) and every draft version, with one owner for each kind of write.

| Tool | Callers | Purpose | Side effects |
| --- | --- | --- | --- |
| `get_style_guide()` | Writer, critic | The client's house style as text and checkable rules | None |
| `get_template(id)` | Writer, critic | A report template's sections, headline rules and coverage box | None |
| `save_findings(run_id, pack)` | Analyst | Store the run's findings pack, write-once | Creates the `reports` row; writes `findings-pack.json` |
| `get_findings(run_id)` | Writer, critic, console | Read the findings pack | None |
| `save_draft(run_id, doc)` | Writer | Store a new draft version | Appends a `report_versions` row |
| `get_draft(run_id)` | Orchestrator (`meta` view), writer, critic, console | Read a draft version, its critic result and editor notes | None |
| `save_critic_result(run_id, version_no, result)` | Orchestrator | Record the critic's verdict on one version | Sets `critic_result` once on that version |

The critic stays read-only: it returns its verdict to the orchestrator in its `check_draft` artifact, and the orchestrator records it. Editor versions, approvals and released PDFs are written by the editor console directly to the report store, not through MCP ([Architecture](03-architecture.md#stores-and-who-writes-them)).

### `get_style_guide` and `get_template`

The style guide and templates are versioned in git with the prompts and ship inside the `mcp-reports` image, so their version is the image's release tag.

```json
[
  {
    "name": "get_style_guide",
    "inputSchema": {"type": "object", "additionalProperties": false},
    "outputSchema": {
      "type": "object", "additionalProperties": false, "required": ["style_guide_version", "text", "rules"],
      "properties": {
        "style_guide_version": {"type": "string"},
        "text": {"type": "string", "description": "Markdown"},
        "rules": {"type": "array", "items": {
          "type": "object", "additionalProperties": false, "required": ["rule_id", "description", "checked_by"],
          "properties": {"rule_id": {"type": "string"}, "description": {"type": "string"},
                         "checked_by": {"enum": ["code", "llm"]}}}}
      }
    }
  },
  {
    "name": "get_template",
    "inputSchema": {
      "type": "object", "additionalProperties": false, "required": ["id"],
      "properties": {"id": {"type": "string", "pattern": "^[a-z][a-z0-9_]*_v[0-9]+$"}}
    },
    "outputSchema": {
      "type": "object", "additionalProperties": false, "required": ["template_id", "sections", "headlines", "coverage_box"],
      "properties": {
        "template_id": {"type": "string"},
        "sections": {"type": "array", "items": {
          "type": "object", "additionalProperties": false,
          "required": ["key", "title", "required", "purpose", "expected_metrics", "empty_statement"],
          "properties": {
            "key": {"type": "string", "pattern": "^[a-z][a-z0-9_]*$"},
            "title": {"type": "string"},
            "required": {"type": "boolean"},
            "purpose": {"type": "string"},
            "expected_metrics": {"type": "array", "items": {"type": "string"}},
            "empty_statement": {"type": "string", "description": "What the section says when it has no data"},
            "tables": {"type": "array", "description": "Tables built by code from the findings pack", "items": {
              "type": "object", "additionalProperties": false, "required": ["table_id", "metrics", "columns"],
              "properties": {"table_id": {"type": "string"},
                             "metrics": {"type": "array", "items": {"type": "string"}},
                             "columns": {"type": "array", "items": {"type": "string"}}}}}
          }}},
        "headlines": {
          "type": "object", "additionalProperties": false, "required": ["count", "rules"],
          "properties": {"count": {"const": 8}, "rules": {"type": "array", "items": {"type": "string"}}}
        },
        "coverage_box": {
          "type": "object", "additionalProperties": false, "required": ["required_items"],
          "properties": {"required_items": {"type": "array", "items": {"enum": [
            "sources_and_volume_by_platform", "language_mix", "share_removed_as_bots", "data_gaps",
            "online_comment_not_whole_population", "no_voting_intention"]}}}
        }
      }
    }
  }
]
```

The headline rules include the two fixed by the PRD: each headline states the dominant sentiment, and none contains an em dash ([PRD FR-13](01-prd.md#fr-13-produce-the-report-content)). Both tools: timeout 5 seconds; `get_template` returns `NOT_FOUND` for an unknown id. Read only.

### `save_findings` and `get_findings`

```json
[
  {
    "name": "save_findings",
    "inputSchema": {
      "type": "object", "additionalProperties": false, "required": ["run_id", "pack"],
      "properties": {
        "run_id": {"$ref": "common.json#/$defs/report_run_id"},
        "pack": {"$ref": "https://psi.internal/schemas/findings-pack/1.json"}
      }
    },
    "outputSchema": {
      "type": "object", "additionalProperties": false, "required": ["report_id", "findings_version", "saved_at", "reused"],
      "properties": {
        "report_id": {"$ref": "common.json#/$defs/report_id"},
        "findings_version": {"type": "string", "pattern": "^[0-9a-f]{64}$", "description": "SHA-256 of the canonical JSON; the build_findings artifact"},
        "saved_at": {"$ref": "common.json#/$defs/instant"},
        "reused": {"type": "boolean"}
      }
    }
  },
  {
    "name": "get_findings",
    "inputSchema": {
      "type": "object", "additionalProperties": false, "required": ["run_id"],
      "properties": {"run_id": {"$ref": "common.json#/$defs/report_run_id"}}
    },
    "outputSchema": {
      "type": "object", "additionalProperties": false, "required": ["report_id", "findings_version", "saved_at", "pack"],
      "properties": {
        "report_id": {"$ref": "common.json#/$defs/report_id"},
        "findings_version": {"type": "string", "pattern": "^[0-9a-f]{64}$"},
        "saved_at": {"$ref": "common.json#/$defs/instant"},
        "pack": {"$ref": "https://psi.internal/schemas/findings-pack/1.json"}
      }
    }
  }
]
```

| Item | Contract |
| --- | --- |
| Schema | The findings pack schema in [Data model](04-data-model.md#findings-pack); `additionalProperties: false` at every level, so no author field can be added |
| Server checks | `pack.run_id` equals the argument and `_meta.run_id`; `pack.snapshot_id` is the run's snapshot; every `figure_id`, `quote_id`, `event_id` and `cluster_id` referenced in the pack exists in it. The checks that need the warehouse (metric versions, quotes resolving to retained mentions, two quotes per `author_hash` at most) run in the analyst before the call ([Data model](04-data-model.md#findings-pack)). |
| Writes | `gs://psi-<env>-docs/reports/<watch_id>/<run_id>/findings-pack.json`, then `findings_pack_uri` and `findings_pack_sha256` on the run's `reports` row, which this call creates with `status = 'drafting'` if absent |
| Limits | Pack at most 512 KiB; timeouts 15 seconds (save) and 10 seconds (get) |
| Specific errors | `REQUEST_INVALID` (schema or reference failure, `details.paths`); `ALREADY_EXISTS` (a different pack is already saved; `details.findings_version` names it, and the analyst reports that version) ; `NOT_FOUND` (`get_findings` before any save) |
| Idempotency | One pack per run: the same pack returns the same version with `reused: true` |

### `save_draft`

Stores one draft as a new version. The draft holds no typed number or quote: figures, quotes and events appear only as placeholders (`{{F012}}`, `{{Q03}}`, `{{E:ev-…}}`) with matching reference lists, so the critic checks them in code without parsing prose ([Writer](agents/writer.md#draft-document-and-placeholders)).

```json
{
  "name": "save_draft",
  "inputSchema": {
    "type": "object", "additionalProperties": false, "required": ["run_id", "doc"],
    "properties": {
      "run_id": {"$ref": "common.json#/$defs/report_run_id"},
      "doc": {"$ref": "https://psi.internal/schemas/draft/1.json"}
    }
  },
  "outputSchema": {
    "type": "object", "additionalProperties": false,
    "required": ["report_id", "version_no", "cycle", "critic_round", "saved_at", "reused"],
    "properties": {
      "report_id": {"$ref": "common.json#/$defs/report_id"},
      "version_no": {"type": "integer", "minimum": 1},
      "cycle": {"type": "integer", "minimum": 1},
      "critic_round": {"type": "integer", "minimum": 0, "maximum": 2},
      "saved_at": {"$ref": "common.json#/$defs/instant"},
      "reused": {"type": "boolean"}
    }
  }
}
```

| Item | Contract |
| --- | --- |
| Schema | The draft document schema in [Writer](agents/writer.md#the-draft-document); `additionalProperties: false` at every level |
| Server checks | `doc.run_id` equals the argument and `_meta.run_id`; `doc.snapshot_id` is the run's snapshot; `findings_version` is the run's saved pack; every required section of `template_id` appears exactly once and no other key appears; every placeholder matches the placeholder grammar, and each block's `figure_refs`, `quote_refs` and `event_refs` list exactly the placeholders in its text; every `figure_id` and `quote_id` exists in the pack, and every `event_id` exists in the policy KB as of the snapshot; exactly eight headlines, none with an em dash |
| Version fields | `cycle` and `critic_round` in the doc must equal the values the server derives: `cycle` is 1 plus the editor send-backs recorded for the report, and `critic_round` is 0 for the cycle's first draft, then 1 and 2. A mismatch is `REQUEST_INVALID`. The server assigns `version_no` (next in the report) and stores the whole doc in `body`, its headlines also in `headlines`, its `prompt_version`, `model_version` and `renderer_version` in their columns, and refuses a null `prompt_version`, `model_version` or `critic_round`, which only editor versions may carry. It records the writer's service account in `created_by` ([Data model](04-data-model.md#reportsreports-and-reportsreport_versions)). |
| Round limit | A fourth writer version in one cycle is refused with `ROUND_LIMIT`: the writer gets at most two rounds of fixes, and a third failure goes to the editor ([System design](02-system-design.md#6-critic-loop)) |
| Limits | Doc at most 512 KiB; timeout 15 seconds |
| Specific errors | `REQUEST_INVALID` (`details.paths`); `ROUND_LIMIT`; `NOT_FOUND` (no findings pack, or unknown template) |
| Idempotency | Keyed by `run_id`, `cycle` and `critic_round`: a repeat returns the version already saved for that key with `reused: true`, and nothing is overwritten |

### `get_draft`

```json
{
  "name": "get_draft",
  "inputSchema": {
    "type": "object", "additionalProperties": false, "required": ["run_id"],
    "properties": {
      "run_id": {"$ref": "common.json#/$defs/report_run_id"},
      "version_no": {"type": "integer", "minimum": 1, "description": "Default: the newest version"},
      "view": {"enum": ["full", "meta"], "default": "full"}
    }
  },
  "outputSchema": {
    "type": "object", "additionalProperties": false,
    "required": ["report_id", "version_no", "cycle", "critic_round", "author_kind", "status", "created_at",
                 "critic_result", "edit_class", "approved", "removed_quote_ids"],
    "properties": {
      "report_id": {"$ref": "common.json#/$defs/report_id"},
      "version_no": {"type": "integer", "minimum": 1},
      "cycle": {"type": "integer", "minimum": 1},
      "critic_round": {"type": ["integer", "null"]},
      "author_kind": {"enum": ["writer", "editor"]},
      "status": {"enum": ["drafting", "checking", "editor_review", "approved"]},
      "created_at": {"$ref": "common.json#/$defs/instant"},
      "critic_result": {"oneOf": [{"type": "null"}, {"$ref": "https://psi.internal/schemas/critic-result/1.json"}]},
      "edit_class": {"enum": ["minor", "substantive", null]},
      "approved": {"type": "boolean"},
      "removed_quote_ids": {"type": "array", "items": {"$ref": "common.json#/$defs/quote_id"}},
      "doc": {"$ref": "https://psi.internal/schemas/draft/1.json", "description": "full view only"},
      "editor_notes": {"type": ["string", "null"], "description": "full view only"}
    }
  }
}
```

`critic_result` has the shape recorded by `save_critic_result` below, and `removed_quote_ids` repeats its list of the same name. The orchestrator is granted the `meta` view only: state, versions and the critic verdict, no text. When a critic result lists `removed_quote_ids`, the `full` view returns the doc with each removed quote's placeholder replaced by a fixed removal note, so an identifying quote never reaches the editor's screen; the stored version is unchanged. Timeout 10 seconds. Specific errors: `NOT_FOUND`. Read only.

### `save_critic_result`

Records the critic's result on the version it checked. The critic holds no write grant: it returns the result as its task artifact, and the orchestrator stores it with this call ([Critic](agents/critic.md#a2a-skills)).

```json
{
  "name": "save_critic_result",
  "inputSchema": {
    "type": "object", "additionalProperties": false, "required": ["run_id", "version_no", "result"],
    "properties": {
      "run_id": {"$ref": "common.json#/$defs/report_run_id"},
      "version_no": {"type": "integer", "minimum": 1},
      "result": {"$ref": "https://psi.internal/schemas/critic-result/1.json"}
    }
  },
  "outputSchema": {
    "type": "object", "additionalProperties": false, "required": ["report_id", "version_no", "recorded_at", "reused"],
    "properties": {
      "report_id": {"$ref": "common.json#/$defs/report_id"},
      "version_no": {"type": "integer", "minimum": 1},
      "recorded_at": {"$ref": "common.json#/$defs/instant"},
      "reused": {"type": "boolean"}
    }
  }
}
```

| Item | Contract |
| --- | --- |
| Schema | The critic result schema in [Critic](agents/critic.md#check_draft) |
| Server checks | `result.run_id` and `result.version_no` equal the arguments; `result.snapshot_id` is the run's snapshot; every `figure_id`, `quote_id` and `event_id` in a fix target exists in the pack or the policy KB; `removed_quote_ids` is empty unless `final` is true; no `instruction` contains any run of 20 or more characters from a quote in the findings pack, so fixes name quotes by `quote_id` and `mention_id`, never by text |
| Writes | `critic_result` on the version, set once, like the approval columns |
| Limits | Result at most 128 KiB; timeout 10 seconds |
| Specific errors | `REQUEST_INVALID` (quote text in an instruction, or an unknown reference); `NOT_FOUND` (version); `ALREADY_EXISTS` (a different result is recorded) |
| Idempotency | The same result for the same version returns `reused: true` |

On a third failure, or when the critic sets `escalate_now`, the result is `final` and `removed_quote_ids` carries the quotes found identifying ([System design](02-system-design.md#6-critic-loop)).

## Meltwater through the relay

The watch builder and the analyst use Meltwater's own remote MCP server, but only through `meltwater-relay`, which holds the credential, narrows the tools per caller and removes author data from every result.

Meltwater's MCP server requires an API customer whose package includes Meltwater MCP, authenticates by OAuth or by an API token in the `apikey` header, and exposes tools that depend on the products in the package ([Meltwater MCP guide][mw-mcp]). Its listed abilities include generating Boolean queries and managing saved searches ([Meltwater connector listing][mw-conn]). The package is a Phase 0 procurement item and a tracked risk ([R-01](risk-register.md)), so the relay's allow-list is written by tool category and mapped to the package's concrete tool names when the package is confirmed in Phase 0.

| Category | Watch builder | Analyst | Rule |
| --- | --- | --- | --- |
| Boolean query help | Allowed | Denied | Drafts and explains the watch's Boolean query |
| Saved searches | Draft only | Denied | May create or update saved searches named `psi-<env>-<watch_id>-v<n>`, where `n` is the draft config version; may not delete a search, change one it did not create, start an export, create an alert or share anything. The recurring export starts only when an admin activates the approved watch ([Architecture](03-architecture.md#new-watch)). |
| Mention search | Read, to test a draft query | Read | Results never become quotes or figures: every quote must resolve to a `mention_id` in the snapshot, and every figure comes from `run_metric` |
| Analytics | Read, to check a draft query's volume | Read | Context for the analyst's search for drivers, never a figure in the findings pack |
| Anything else in the package | Denied | Denied | Refused with `PERMISSION_DENIED` |

What the relay does on every call:

1. **Identity and grant.** Cloud Run IAM admits only the watch builder's and the analyst's service accounts; the relay maps the caller to its column above. `tools/list` returns only the caller's allowed tools.
2. **`run_id`.** Required in `_meta`, exactly as on the built servers; the relay strips PSI's `_meta` keys before forwarding.
3. **Argument screen.** Refuses, with `FORBIDDEN_ARGUMENT`, any argument or Boolean query that selects by account (an author, handle or account-id operator or filter), so the bought server cannot be used to look up a person.
4. **Credential.** Adds the Meltwater token, read from Secret Manager, to the upstream request. Agents never see it, and it never appears in a log or a result ([R-21](risk-register.md)).
5. **Result screen.** Passes only the fields on a per-tool response allow-list, fixed in Phase 0 from the package's tool schemas, and drops everything else, including author names, handles, account ids, profile links and post URLs. It replaces `@handle` tokens in returned text with `@user`, the same rule collectors apply at ingest.
6. **Budget.** Meltwater API pricing counts daily analytics calls among its bases ([Meltwater API pricing basis][mw-price]), so the relay caps calls at 50 per report run for the analyst and 100 per watch draft for the watch builder, and returns `CALL_BUDGET_EXCEEDED` beyond that ([R-27](risk-register.md)). These caps are a backstop: each agent's own limits are lower ([Analyst](agents/analyst.md), [Watch builder](agents/watch-builder.md)), so the relay refuses only when an agent misbehaves.
7. **Audit.** One `ops.audit_log` row per call, with target `meltwater.<tool>`, the screened arguments and the result size.

Relay errors: `PERMISSION_DENIED` (tool not allowed for the caller), `FORBIDDEN_ARGUMENT`, `CALL_BUDGET_EXCEEDED` (not retryable within the run), `UPSTREAM_ERROR` (Meltwater returned an error; retryable when Meltwater signals a rate limit or a server fault), `UNAVAILABLE` (Meltwater unreachable; retryable). A Meltwater MCP outage never blocks a report: the analyst's figures and quotes come from the warehouse and retrieval, so the analyst notes the gap and continues ([Meltwater outage runbook](runbooks/meltwater-outage.md)).

## Access matrix

Each cell is a grant on the caller's service account; a call outside its cell is refused by the server and audited as `denied`. R is read, W is an owned write, D is drafting a Meltwater saved search. This matrix repeats the one in [Architecture](03-architecture.md#mcp-access-matrix) and adds the views and subsets that each grant carries.

| Server | Tool | Orch. | Watch builder | Hygiene | Classifier | Analyst | Writer | Critic | Console |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| warehouse | `query_mentions` | | | R (`scoring`) | R (`labelling`) | R (`quote`) | | R (`quote`, code only) | R (`quote`; editor and analyst roles) |
| warehouse | `run_metric` | | | R | R | R | | R | R |
| warehouse | `get_snapshot` | R | | R | R | R | | R | |
| warehouse | `freeze_snapshot` | W | | | | | | | |
| warehouse | `seal_snapshot` | W | | | | | | | |
| warehouse | `record_run_state` | W | | | | | | | |
| warehouse | `write_classifications` | | | | W | | | | |
| warehouse | `write_hygiene` | | | W | | | | | |
| retrieval | `search_mentions` | | | | | R | | R | |
| retrieval | `search_policy` | | | | | R | R | R | |
| retrieval | `search_reports` | | | | | R | R | R | |
| retrieval | `search_examples` | | | | R | | | | |
| policy-kb | `get_policy` | | R (with draft) | R | R | R | R | R | |
| policy-kb | `get_events` | | R | | | R | R | R | |
| reports | `get_style_guide` | | | | | | R | R | |
| reports | `get_template` | | | | | | R | R | |
| reports | `save_findings` | | | | | W | | | |
| reports | `get_findings` | | | | | | R | R | R |
| reports | `save_draft` | | | | | | W | | |
| reports | `get_draft` | R (`meta`) | | | | | R | R | R |
| reports | `save_critic_result` | W | | | | | | | |
| Meltwater (relay) | Saved searches, Boolean query help | | D | | | | | | |
| Meltwater (relay) | Mention search, analytics | | R | | | R | | | |

Console role rules: editors and analysts may use all four console grants; admins may use `run_metric`, `get_findings` and `get_draft` but not the `quote` view; annotators reach no MCP tool ([PRD FR-18](01-prd.md#fr-18-enforce-roles)).

Explicit denials, each covered by a contract test:

- **The writer reads no raw comment.** It has no grant on `query_mentions` or `search_mentions` and none on the Meltwater relay; its only route to comment text is the vetted quotes in the findings pack.
- **No tool takes `author_hash` as input.** Nothing can search, list or filter by author ([ADR 0009](adr/0009-aggregate-only-reporting.md)).
- **`author_hash` leaves the warehouse in two views only**: `scoring` to hygiene, and `quote` to the analyst, the critic and the console, and only for mentions named by id. The analyst's and the critic's code use it to keep at most two quotes per author and drop it before any model call; no retrieval result carries it.
- **`author_signals` go to hygiene alone**, in the `scoring` view.
- **Each write tool has one owner**: classifications (classifier), hygiene flags (hygiene), freeze, seal and run states (orchestrator), findings (analyst), drafts (writer), critic results (orchestrator). The critic and the watch builder write nothing through the built servers.
- **The classifier's examples come only from the few-shot pool** through `search_examples`; it has no `search_mentions` grant.
- **The watch builder has no warehouse grant**, and the console has no write or search grant.
- **No tool exposes the raw bucket** or a mention's URL.

## Audit record of a call

Every call to a built server or the relay writes one row to `ops.audit_log` ([Data model](04-data-model.md#opsaudit_log)) and one Cloud Logging line tagged with the same `run_id` ([SLOs and observability](12-slos-and-observability.md)).

| Column | Value for an MCP call |
| --- | --- |
| `run_id`, `watch_id` | From `_meta` and the arguments |
| `actor_kind`, `actor` | `agent` or `service` and the caller's service account; `person` and the SSO principal for console calls, with the console recorded in `params.via` |
| `action`, `target` | `mcp.call`; `<server>.<tool>`, for example `retrieval.search_mentions` |
| `params` | Arguments as ids and parameters. Free-text arguments (`text` on the search tools) become `text_sha256` and `text_len`; bodies of packs, drafts and critic results become their SHA-256 and size. On failure, `error_code`. |
| `result`, `rows_returned`, `latency_ms` | `ok`, `denied` or `error`; rows or results returned; time spent |

An illustrative `params` value for a `search_mentions` call:

```json
{"watch": "fuel_subsidy", "period": {"start": "2027-01-04T00:00:00", "end": "2027-01-11T00:00:00"},
 "aspect": "allowance", "k": 10, "text_sha256": "<64 hex characters>", "text_len": "<length>",
 "a2a_task_id": "<task id>"}
```

The audit table's `CHECK` rejects the keys `text`, `quote`, `comment`, `author_signals`, `handle` and `display_name` at the top level, and the shared logging library rejects them at any depth.

## Contract tests

Contract tests run in CI against every server build, in dev on recorded fixtures only, and again in staging before promotion. The Phase 1 in-process tools pass the same tests, and the recorded-fixture tests rerun unchanged against the Phase 2 services ([ADR 0006](adr/0006-a2a-between-agents-mcp-for-tools.md)).

| Test | What it asserts | Guards |
| --- | --- | --- |
| No handle fields | Walking every published `outputSchema` and every relay response allow-list finds no property named `handle`, `username`, `user_name`, `screen_name`, `display_name`, `author`, `author_name`, `profile_url`, `user_id`, `account_id`, `avatar_url` or `byline`, and `additionalProperties` is false on every object | [ADR 0009](adr/0009-aggregate-only-reporting.md), R-09 |
| `author_hash` placement | `author_hash` appears only in the `scoring` and `quote` row schemas of `query_mentions`; a `quote` call without a `mention_id` filter is refused; `author_signals` appear only in `scoring` | NFR-4 |
| No author input | No `inputSchema` has a property containing `author`; a 64-hex string in any argument returns `FORBIDDEN_ARGUMENT` | ADR 0009 |
| `run_id` required | Every tool, called without `_meta.run_id`, returns `RUN_ID_REQUIRED` and writes a `denied` audit row; a mismatched argument `run_id` returns `RUN_ID_MISMATCH` | FR-19 |
| Grants match the matrix | For every service account and tool, allow or deny matches the [access matrix](#access-matrix), views and subsets included; `tools/list` lists exactly the granted tools | NFR-5, R-21 |
| Writer denial | The writer's service account gets `PERMISSION_DENIED` on `query_mentions`, `search_mentions` and the relay | FR-12 |
| No SQL path | No input property accepts free SQL or table names; the `run_metric` name enum equals the metric library's registry of 19 names | [ADR 0005](adr/0005-rag-never-counts.md) |
| Metric fixtures | Every metric version passes its fixture test with hand-computed expected values; retired versions still pass | ADR 0005 |
| Determinism | `run_metric` twice on one sealed snapshot gives byte-identical results, including `net_sentiment_range` and `theme_clusters` | NFR-3 |
| Snapshot guards | Metrics and the `quote` view on a frozen snapshot return `SNAPSHOT_NOT_SEALED`; a tampered fingerprint returns `SNAPSHOT_MISMATCH`, not a number; writes under a sealed report run return `SNAPSHOT_SEALED` | FR-16 |
| Write idempotency | Replaying each write tool's call inserts no row and returns `reused` or `rows_present` | NFR-8 |
| Whole requests only | `write_classifications` with one bad item writes none of the 50 | [ADR 0008](adr/0008-batch-labelling-50-per-request.md) |
| Author spread | A fixture with five matching mentions from one `author_hash` yields at most two in `search_mentions` | NFR-4 |
| Pool only | A held-out item planted in a fixture never appears in `search_examples`, and cannot be inserted into `vectors.gold_examples` | NFR-1 |
| Reranker fails closed | With `retrieval-models` reranking down, every text search returns `RERANKER_UNAVAILABLE`, never unreranked results | [ADR 0004](adr/0004-self-hosted-embeddings-and-reranker.md) |
| Audit hygiene | Every call (ok, denied, error) writes exactly one audit row; free text appears only as hash and length; no forbidden key at any depth | FR-19 |
| Relay screens | On recorded Meltwater responses, author fields and profile links are dropped and `@handle` tokens become `@user`; disallowed tools and account-selecting arguments are refused; the token appears in no log line or result | R-09, R-21 |
| Error hygiene | No error message contains any argument value or stored text | R-20 |

## Related documents

- [PRD](01-prd.md): FR-12, FR-16, FR-18, FR-19, NFR-3, NFR-4 and NFR-5, which these contracts serve
- [System design](02-system-design.md): named metric methods, the daily pipeline, the report-day run and failure handling
- [Architecture](03-architecture.md): servers, the relay, the access matrix and interface conventions
- [Data model](04-data-model.md): the tables, the as-of function, the findings pack schema and the audit log these tools read and write
- [RAG and context](06-rag-and-context.md): retrieval pipeline and context packets
- [Evaluation plan](07-evaluation-plan.md): metric fixtures, gold set and the release gate
- [Security and threat model](11-security-and-threat-model.md) and [SLOs and observability](12-slos-and-observability.md)
- [Agents overview](agents/README.md) and the specs that use these tools: [orchestrator](agents/orchestrator.md), [watch builder](agents/watch-builder.md), [hygiene](agents/hygiene.md), [classifier](agents/classifier.md), [analyst](agents/analyst.md), [writer](agents/writer.md), [critic](agents/critic.md)
- ADRs: [0001](adr/0001-licensed-and-official-data-only.md), [0004](adr/0004-self-hosted-embeddings-and-reranker.md), [0005](adr/0005-rag-never-counts.md), [0006](adr/0006-a2a-between-agents-mcp-for-tools.md), [0007](adr/0007-deterministic-orchestrator-and-hygiene.md), [0008](adr/0008-batch-labelling-50-per-request.md), [0009](adr/0009-aggregate-only-reporting.md)
- Runbooks: [Report day](runbooks/report-day.md), [Batch job failure](runbooks/batch-job-failure.md), [Meltwater outage](runbooks/meltwater-outage.md)
- [Risk register](risk-register.md), [Glossary](glossary.md), [Roadmap](roadmap.md)

## Sources

- [Meltwater MCP guide][mw-mcp]
- [Meltwater connector listing][mw-conn]
- [Meltwater API pricing basis][mw-price]
- [multilingual-e5-large][e5]
- [bge-reranker-v2-m3][bge]
- [MCP specification, tools (version 2026-07-28)][mcp-tools]
- [MCP specification, base protocol overview (version 2026-07-28)][mcp-basic]

[mw-mcp]: https://developer.meltwater.com/guides/meltwater-mcp/overview
[mw-conn]: https://claude.com/marketplace/connectors/meltwater
[mw-price]: https://help.meltwater.com/en/articles/4723223-exporting-your-data-with-the-meltwater-api
[e5]: https://huggingface.co/intfloat/multilingual-e5-large
[bge]: https://huggingface.co/BAAI/bge-reranker-v2-m3
[mcp-tools]: https://modelcontextprotocol.io/specification/latest/server/tools
[mcp-basic]: https://modelcontextprotocol.io/specification/2026-07-28/basic/index
