# Orchestrator agent

*Status: Development in progress · Not yet deployed · Deployment plan complete · Last updated: December 2026*

The orchestrator is the hub of PSI's agent layer: a deterministic Python service on Cloud Run, with no LLM, that opens runs, freezes and seals snapshots, hands tasks to the six specialist agents over A2A, tracks and retries them, and escalates to the editor. Cloud Workflows holds each run's durable step sequence and calls the orchestrator step by step; the orchestrator makes every decision about what happens next. On report day it takes a weekly run from the 07:00 MYT freeze to a checked draft with the editor by 10:00 MYT, through at most two rounds of writer fixes, and it never skips a check to meet that time ([ADR 0007](../adr/0007-deterministic-orchestrator-and-hygiene.md)).

## Contents

- [Purpose](#purpose)
- [A2A skills](#a2a-skills)
- [MCP tools granted](#mcp-tools-granted)
- [Model and settings](#model-and-settings)
- [Context packet](#context-packet)
- [Procedure](#procedure)
- [Prompt outline](#prompt-outline)
- [Output validation](#output-validation)
- [Failure modes](#failure-modes)
- [Observability](#observability)
- [Security and privacy](#security-and-privacy)
- [Testing](#testing)
- [Related documents](#related-documents)
- [Sources](#sources)

## Purpose

The orchestrator controls runs; it never reads comment text, never computes a figure and never writes a word of a report.

| It does | It never does |
| --- | --- |
| Decides which watches are due each day and opens one run per watch per report day | Calls a model: its service account has no Vertex AI role |
| Freezes the snapshot at 07:00 MYT and seals it after catch-up and the period-wide hygiene pass | Reads or passes comment text: every message carries references only |
| Sends each step to the right specialist as an A2A task, with `contextId` = `run_id` | Lets one specialist call another; it is the only A2A client of the six |
| Runs the writer and critic loop, at most two rounds of fixes, and routes a third failure to the editor | Approves, edits or releases a report; only the editor does |
| Queues daily batch labelling jobs, at most 4 running at once | Submits or cancels a Vertex AI batch job itself; the classifier does |
| Retries a failed task once, then escalates | Swaps models on an outage, or skips a check to meet 10:00 MYT |

It serves three kinds of run, all identified by a `run_id` that is also the A2A `contextId`:

| Kind | `run_id` | Started by | Workflow |
| --- | --- | --- | --- |
| `report` | `r-<watch_id>-<w or m><period start yyyymmdd>`, for example `r-fuel_subsidy-w20270104` | Cloud Scheduler job `report-day` at 07:00 MYT; or `start_run` for a re-run or a held period | `report-run` |
| `daily` | `d-<watch_id>-<MYT date yyyymmdd>`, for example `d-fuel_subsidy-20270105` | Cloud Scheduler job `daily` at 00:30 MYT; or `start_run` to resume a failed day | `daily-cycle` |
| `watch_draft` | `wd-<watch_id>-v<draft config version>`, for example `wd-fuel_subsidy-v2` | `start_run` from the editor console when an admin opens a draft watch | `watch-draft` |

In Phase 1 the orchestrator's run steps run in one process with the other agents, behind the same skill and step interfaces; the critic and watch builder join in Phase 2, and until then report checks are done by hand ([Roadmap](../roadmap.md#phase-1-one-watch)).

## A2A skills

The orchestrator serves two skills, and its only A2A caller is the editor console. Both are short tasks that complete in one request; neither uses push notifications. The schemas below validate the `input` of the message's data part and the data of the returned artifact ([Agents overview](README.md#a2a-protocol)).

| Skill | Caller | Purpose | Refused when |
| --- | --- | --- | --- |
| `start_run` | Editor console, on behalf of a signed-in person whose role the console has checked ([FR-18](../01-prd.md#fr-18-enforce-roles)) | Start a watch draft, re-run a report from its snapshot, open a report for a period held by a drift hold, or resume a failed daily execution | The watch is unknown or retired; a report run is already approved; a report is asked for a watch still on drift hold; a draft is asked for a watch that is not in `draft` state and has no pending edit |
| `run_status` | Editor console | Show a run's state, current step, tasks and latest draft version | The `run_id` is unknown |

### `start_run` input

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "psi/agents/orchestrator/start_run.input",
  "type": "object",
  "additionalProperties": false,
  "required": ["kind", "watch_id", "requested_by"],
  "properties": {
    "kind": { "enum": ["report", "daily", "watch_draft"] },
    "watch_id": { "type": "string", "pattern": "^[a-z][a-z0-9_]*$" },
    "run_id": {
      "type": "string",
      "pattern": "^r-[a-z][a-z0-9_]*-[wm][0-9]{8}$",
      "description": "Report re-run: the existing run to resume from its snapshot"
    },
    "period_start": {
      "type": "string",
      "format": "date",
      "description": "Report for a held period: MYT start date of a period that has no run"
    },
    "date": {
      "type": "string",
      "format": "date",
      "description": "Daily: MYT date of the execution to start or resume"
    },
    "draft_config_version": {
      "type": "integer",
      "minimum": 1,
      "description": "Watch draft: the config version the admin opened"
    },
    "requested_by": {
      "type": "string",
      "description": "SSO principal of the signed-in person, as verified by the console"
    }
  },
  "allOf": [
    { "if": { "properties": { "kind": { "const": "report" } } },
      "then": { "oneOf": [ { "required": ["run_id"] }, { "required": ["period_start"] } ] } },
    { "if": { "properties": { "kind": { "const": "daily" } } },
      "then": { "required": ["date"] } },
    { "if": { "properties": { "kind": { "const": "watch_draft" } } },
      "then": { "required": ["draft_config_version"] } }
  ]
}
```

### `start_run` output

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "psi/agents/orchestrator/start_run.output",
  "type": "object",
  "additionalProperties": false,
  "required": ["run_id", "kind", "watch_id", "attempt", "workflow_execution", "created"],
  "properties": {
    "run_id": {
      "type": "string",
      "pattern": "^(r-[a-z][a-z0-9_]*-[wm][0-9]{8}|d-[a-z][a-z0-9_]*-[0-9]{8}|wd-[a-z][a-z0-9_]*-v[0-9]+)$"
    },
    "kind": { "enum": ["report", "daily", "watch_draft"] },
    "watch_id": { "type": "string" },
    "attempt": { "type": "integer", "minimum": 1 },
    "workflow_execution": { "type": "string", "description": "Cloud Workflows execution name" },
    "created": {
      "type": "boolean",
      "description": "false when an execution for this run was already active and is returned instead of a new one"
    }
  }
}
```

### `run_status` input and output

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "psi/agents/orchestrator/run_status.input",
  "type": "object",
  "additionalProperties": false,
  "required": ["run_id"],
  "properties": { "run_id": { "type": "string" } }
}
```

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "psi/agents/orchestrator/run_status.output",
  "type": "object",
  "additionalProperties": false,
  "required": ["run_id", "kind", "watch_id", "attempt", "state", "tasks", "updated_at"],
  "properties": {
    "run_id": { "type": "string" },
    "kind": { "enum": ["report", "daily", "watch_draft"] },
    "watch_id": { "type": "string" },
    "attempt": { "type": "integer", "minimum": 1 },
    "state": {
      "enum": ["opened", "frozen", "sealed", "analysing", "drafting", "checking",
               "editor_review", "approved", "completed", "drafted", "failed"],
      "description": "Report runs use the psi.runs states; daily runs end completed, watch drafts end drafted"
    },
    "current_step": { "type": ["string", "null"] },
    "snapshot_id": { "type": ["string", "null"] },
    "cycle": { "type": ["integer", "null"], "minimum": 1, "description": "1 plus editor send-backs" },
    "critic_round": { "type": ["integer", "null"], "minimum": 0, "maximum": 2 },
    "latest_draft_version": { "type": ["integer", "null"], "minimum": 1 },
    "critic_passed": { "type": ["boolean", "null"] },
    "checkpoints": {
      "type": "object",
      "additionalProperties": false,
      "properties": {
        "catchup_stop": { "$ref": "#/$defs/checkpoint" },
        "at_risk_warning": { "$ref": "#/$defs/checkpoint" },
        "draft_due": { "$ref": "#/$defs/checkpoint" }
      }
    },
    "tasks": {
      "type": "array",
      "items": {
        "type": "object",
        "additionalProperties": false,
        "required": ["dispatch_id", "agent", "skill", "task_attempt", "state"],
        "properties": {
          "dispatch_id": { "type": "string" },
          "agent": { "type": "string" },
          "skill": { "type": "string" },
          "task_attempt": { "enum": [1, 2] },
          "state": { "enum": ["queued", "working", "input-required", "completed", "failed"] },
          "reason": { "type": ["string", "null"] },
          "dispatched_at": { "type": ["string", "null"], "format": "date-time" },
          "ended_at": { "type": ["string", "null"], "format": "date-time" }
        }
      }
    },
    "queue_position": { "type": ["integer", "null"], "minimum": 1 },
    "open_escalations": { "type": "array", "items": { "type": "string" } },
    "updated_at": { "type": "string", "format": "date-time" }
  },
  "$defs": {
    "checkpoint": { "enum": ["pending", "met", "missed", "not_applicable"] }
  }
}
```

A refused `start_run` ends as a failed task with reason `invalid_input` (schema) or `bad_reference` (unknown watch, unknown or approved run, wrong watch state). Calling `start_run` for a run whose execution is still active returns that execution with `created: false`, so a double click in the console starts nothing twice.

## MCP tools granted

The orchestrator holds the fewest tool grants of any agent, and two of its writes have no other owner: it alone freezes and seals snapshots ([MCP access matrix](../03-architecture.md#mcp-access-matrix)).

| Server | Tool | Access | Used for |
| --- | --- | --- | --- |
| warehouse | `freeze_snapshot(run_id, watch, period)` | Write (orchestrator only) | Fix `snapshot_id`, the period, the ingest high-water mark and every pin at 07:00 MYT; writes the `frozen` row of `psi.runs`. Returns the completeness check: source-day volumes against the trailing 28-day median, and the retained mentions still without a current-version label |
| warehouse | `seal_snapshot(run_id)` | Write (orchestrator only) | Fix `sealed_at`, counts, `mention_set_fingerprint` and daily aggregates once every task writing rows for the period has completed |
| warehouse | `record_run_state(run_id, state, detail)` | Write (orchestrator only) | Append the other state rows of `psi.runs` (`opened`, `analysing`, `drafting`, `checking`, `editor_review`, `approved`, `failed`), with ids and versions only in `detail` |
| warehouse | `get_snapshot(run_id)` | Read | On a re-run, learn whether the run froze or sealed and read its pins; fill `snapshot_id` in `run_status` |
| reports | `get_draft(run_id)` | Read | Confirm that a draft version, its critic result or an editor approval exists before acting on it |
| reports | `save_critic_result(run_id, version_no, result)` | Write (orchestrator only) | Store the critic's returned result on the draft version, once; the critic itself holds no write grant |

It has no grant on `query_mentions`, `run_metric`, `search_*`, `get_policy`, `get_events`, `get_findings` or any Meltwater tool, so it has no path to a comment's text. Every call carries the run's `run_id` in `_meta`; the daily execution id and the watch-draft id fill the same field.

Apart from MCP, the orchestrator reads and writes its own control tables in the Cloud SQL `ops` schema (see [Run records](#run-records)), as [Architecture](../03-architecture.md#stores-and-who-writes-them) assigns.

## Model and settings

**Model: none.** The orchestrator makes no model call and its service account holds no Vertex AI role. [ADR 0007](../adr/0007-deterministic-orchestrator-and-hygiene.md) gives the reasons, and each is a property the design depends on:

- **Same snapshot, same path.** A re-run must take the same steps and give the same figures ([NFR-8](../01-prd.md#nfr-8-recoverability)); a planner model could choose differently on a second run.
- **Auditable control.** Every branch is a line of reviewed code with a test, not a reasoning trace.
- **No injection path.** Comments are written by the public, including coordinated campaigns ([R-04](../risk-register.md#data), [R-20](../risk-register.md#security)). A component that reads no text and calls no model cannot be steered by text.
- **Known steps.** The step order never changes between runs; only timing, failures and retries do, and those are code paths.

**Settings.** Behaviour that a model's settings would otherwise hold lives in a versioned configuration file deployed with the service. Its version is recorded on every run's `opened` row, so a run's control behaviour traces like a prompt version does.

```yaml
# orchestrator config (illustrative layout; values are the design settings)
config_version: 1
timezone: UTC+8                      # MYT, no daylight saving
checkpoints:                         # scheduled report-day runs only
  freeze: "07:00"
  catchup_stop: "08:00"
  at_risk_warning: "09:30"
  draft_due: "10:00"
writer_fix_rounds: 2                 # a third critic failure goes to the editor
orchestrator_task_retries: 1         # after the agent's own two retries
batch_queue:
  max_concurrent_jobs: 4             # Vertex AI default per project
  reserve_retry_slot_from_active_watches: 3
  followup_jobs_per_daily_execution: 2   # resubmit once, then split 5 x 10
step_timeouts:                       # initial settings, tuned in Phase 2 rehearsals
  score_mentions: 30m
  score_period: 30m
  classify_batch: none               # bounded by the batch job's 24-hour window
  classify_catchup: "08:15"          # skill stops itself at 08:00 MYT
  build_findings: 45m
  write_draft: 20m
  check_draft: 15m
  draft_watch: 30m
poll_interval:
  classify_batch: 30m
  default: 5m
```

The step timeouts are initial design settings, not measurements; Phase 2 report-day rehearsals in staging set them from observed task times, as the A2A latency check in [ADR 0006](../adr/0006-a2a-between-agents-mcp-for-tools.md) requires.

## Context packet

**None.** The orchestrator builds no context packet, because nothing it does needs a model. What it sends each specialist is a reference-only message whose data part is `{"skill": ..., "input": {...}}`.

| Skill sent | `input` the orchestrator supplies | Where the references come from |
| --- | --- | --- |
| `score_mentions` | `run_id` (daily id), `watch_id`, mention id range | The daily execution's load window, as the `normaliser` step reports it |
| `classify_batch` | `run_id` (daily id), `watch_id`, `mode` (`daily` or `followup`), `versions` from `ops.classifier_releases`, and for `daily` the `mention_range` | The daily cut's load window; a `followup` task carries no range and submits only requests due a retry or a split |
| `classify_catchup` | `run_id`, `watch_id`, `snapshot_id`, `mention_range` (the period and the load window up to `ingest_hwm`), `stop_at` 08:00 MYT | `freeze_snapshot`: the period, `ingest_hwm` and the completeness check's unlabelled count |
| `score_period` | `run_id`, `snapshot_id` | `freeze_snapshot` |
| `build_findings` | `run_id`, `snapshot_id` | The sealed snapshot |
| `write_draft` | `run_id`, `findings_version`, and on a revision `revise` (`from_version_no` and `reason`: `critic_fixes` or `editor_send_back`) | The `build_findings` artifact; the last `check_draft` artifact; the console's send-back callback |
| `check_draft` | `run_id`, `snapshot_id`, draft version | The `write_draft` artifact, or the editor's version on a re-check |
| `draft_watch` | `run_id` (watch-draft id), `watch_id`, draft config version | `start_run` |

An illustrative message for the analyst step:

```json
{
  "skill": "build_findings",
  "input": {
    "run_id": "r-fuel_subsidy-w20270104",
    "snapshot_id": "s-fuel_subsidy-w20270104"
  }
}
```

The message id is `r-fuel_subsidy-w20270104/build_findings/1/1` and the `contextId` is the `run_id`. Notes from the critic and the editor stay in the report store; the flags tell the writer to read them through `get_draft`.

## Procedure

The orchestrator's procedure is a fixed step list per kind of run, executed through four step calls from Cloud Workflows. The workflow holds the waiting, the HTTP-level retries and the timers; the orchestrator holds the state and every decision.

### Step interface

Cloud Workflows calls the orchestrator over HTTPS at `https://orchestrator.internal/steps/<step>`, authenticated with the workflow's own service account ([Architecture](../03-architecture.md#step-interface-and-console-callbacks)). Every call is idempotent, so Workflows may retry it on a transport error.

| Step | Called by | Request | Response | What the orchestrator does |
| --- | --- | --- | --- | --- |
| `due_watches` | The first step of the dispatcher execution that the `daily` (00:30 MYT) or `report-day` (07:00 MYT) scheduler job starts | `rhythm` (`daily` or `report`), MYT `date` | Watches to start, each with its `run_id`; watches skipped, each with a reason (`paused`, `not_due`, `drift_hold`, `approved`) | Daily: every `active` watch, including one on drift hold. Report: every `active` watch whose report day is `date` (Monday for weekly; for monthly, the first working day of the month from the working-day calendar admins keep). A due watch on drift hold gets no run and raises a notice to the editor. The dispatcher then starts one execution per watch. |
| `open_run` | The first step of each per-watch execution | `kind`, `watch_id`, `run_id`, `workflow_execution` | `run_id`, `attempt`, `snapshot_id`, state, the step to resume from, checkpoint times | Records the run and its owning execution. Report: checks the watch is active and not on hold, calls `freeze_snapshot` (or reuses the frozen pins on a re-run), runs the completeness check, raises any completeness escalation, and withdraws the watch's unsubmitted daily `classify_batch` from the queue, since catch-up now owns those mentions. |
| `dispatch_task` | Each A2A step, and each poll while a task is open | `run_id`, `step`, `skill`, `input`, `callback_url`, `action` (`send` or `poll`), `dispatch_id` on a poll | `dispatch_id`, task state, `wait_until`, and on a final state the outcome with `next` | On `send`: checks the registry, queues a batch job or sends the A2A message with a push-notification config, records the task. On `poll`: reads the task, applies checkpoints, timeouts and the one retry. On a final state: validates the artifact, records the run state, decides `next`, calls the callback. |
| `close_run` | The last step | `run_id`, outcome (`approved`, `completed`, `drafted`, `failed`), reason | Final state | Writes the final state, frees any queue slot, closes open escalations that the outcome settles, raises one if the run failed. For `approved`, first confirms through `get_draft` that an approved version exists. |

The loop between `dispatch_task` and the agent works the same for every skill:

```mermaid
sequenceDiagram
    autonumber
    participant WF as Workflow execution
    participant ORC as Orchestrator
    participant AG as Specialist agent
    WF->>ORC: dispatch_task send, with callback URL
    ORC->>ORC: check card registry, record task
    ORC->>AG: A2A send message, contextId run_id
    AG-->>ORC: task working
    ORC-->>WF: dispatch_id and wait_until
    Note over WF: waits for the callback until wait_until
    alt push notification arrives
        AG->>ORC: push, task completed or failed
        ORC->>AG: get task
        ORC->>ORC: validate artifact, record state, decide next
        ORC->>WF: callback with outcome and next
    else wait_until passes first
        WF->>ORC: dispatch_task poll
        ORC->>AG: get task
        Note over ORC: checkpoints, step timeout, one retry
        ORC-->>WF: new wait_until, or final outcome
    end
```

Notice that the workflow never decides a branch: it waits, polls, and follows the `next` value the orchestrator returns, so a lost push notification costs at most one poll interval and every decision stays in tested code.

`wait_until` is the earliest of the next poll time, the step timeout and the next report-day checkpoint, so a poll always lands on 09:30 and 10:00 MYT while a task is open. A step that begins after a checkpoint has passed applies that checkpoint at once.

### Report run states

A report run moves through the `psi.runs` states ([Data model](../04-data-model.md#runs)); every transition appends a row through `freeze_snapshot`, `seal_snapshot` or `record_run_state`.

```mermaid
stateDiagram-v2
    [*] --> opened: open_run at 07:00 MYT
    opened --> frozen: freeze_snapshot, completeness check
    state frozen {
        [*] --> late_arrivals
        late_arrivals --> catch_up: score_mentions and embed done
        catch_up --> period_hygiene: classify_catchup done or 08:00 stop
        period_hygiene --> [*]: score_period done
    }
    frozen --> sealed: seal_snapshot
    sealed --> analysing: build_findings sent
    analysing --> drafting: findings pack valid
    drafting --> checking: draft saved, check_draft sent
    checking --> drafting: fail, not final, notes to writer
    checking --> editor_review: pass, or final failure with notes
    editor_review --> editor_review: edit with a changed figure or quote, re-checked
    editor_review --> drafting: send back, new cycle
    editor_review --> approved: approve
    approved --> [*]: close_run, editor releases the PDF
    frozen --> failed: task failed after retries
    analysing --> failed: task failed after retries
    drafting --> failed: task failed after retries
    checking --> failed: task failed after retries
    failed --> opened: re-run, same run_id and snapshot_id
```

Notice that the snapshot is sealed before any LLM reads it, that every loop (critic fixes, send-back, edit re-check) stays on the same snapshot, and that only the editor's decision leads to `approved`.

| State | Entered when | Orchestrator actions | Leaves when |
| --- | --- | --- | --- |
| `opened` | `open_run` for a due watch, or a re-run | Records the run, its owning execution and the config version | The freeze succeeds |
| `frozen` | `freeze_snapshot` returns | Completeness check; then, in order: `score_mentions` and the `embed` job for mentions that landed after the last daily cut; `classify_catchup` for retained mentions without a current-version label (skipped if there are none); `score_period` over the whole period | Every task writing rows for the period has completed |
| `sealed` | `seal_snapshot` returns; called by the `dispatch_task` that sends `build_findings`, so the seal and the first read are one step | Sends `build_findings` | Task sent |
| `analysing` | `build_findings` sent | Waits; on completion, validates the artifact and reads the findings pack version | Findings pack valid |
| `drafting` | `write_draft` sent: first draft, a fix round, or a send-back | Sets `critic_round` (0 for a first draft, then 1 and 2) and `cycle` | Draft version returned |
| `checking` | `check_draft` sent | Stores the result with `save_critic_result`, then routes on it. `verdict` pass: `next = editor_review`. Fail with `final` false: `next = write_draft` with the critic notes flag. Fail with `final` true (a third failure, or `escalate_now` because the findings pack itself is wrong): `next = editor_review`, marked failed, with `removed_quote_ids` already set by the critic; `escalate_now` also alerts the platform engineer at once | Critic result returned |
| `editor_review` | Pass, or a final failure | Raises the link-only "draft ready" notice; records whether 10:00 MYT was met; waits for the console's callback | The editor approves, edits or sends back |
| `approved` | `close_run(approved)` after `get_draft` shows an approved version | Closes the run; the workflow then runs `embed` on the approved sections for `search_reports` | Terminal |
| `failed` | A task fails after the orchestrator's retry, or a step cannot complete | Raises the escalation; keeps every output already produced | A re-run, which reuses `run_id` and `snapshot_id` |

The editor's decision arrives through the console's callback to the workflow ([Architecture](../03-architecture.md#editor-send-back)):

- **Approve.** The workflow calls `close_run(approved)`. The editor then releases the PDF from the console; the orchestrator plays no part in release.
- **Send back.** A new cycle starts on the same snapshot: `write_draft` with the editor notes flag, then `check_draft`, with the same two-round limit.
- **Edit that changes a figure or a quote.** `check_draft` runs on the editor's version before the approval completes. The result goes back to the editor either way; it starts no writer round.

If a run is still in `editor_review` when the next period's run freezes, the new snapshot pins the last approved run as its previous run, so period change always compares with what the client was told.

### Report-day checkpoints

The four checkpoints exist to warn early, never to skip a check ([System design](../02-system-design.md#step-deadlines)).

| Time (MYT) | Checkpoint | Orchestrator action | If missed |
| --- | --- | --- | --- |
| 07:00 | Freeze | The `report-day` job starts the dispatcher; `open_run` freezes each due watch's snapshot | A freeze that fails after the step's retries fails the run and escalates to the platform engineer and the editor |
| 08:00 | Catch-up stops | `classify_catchup` stops itself at 08:00; the step timeout of 08:15 covers its final write | Mentions still unlabelled are excluded from figures and stated in the coverage and limits box; the platform engineer is told |
| 09:30 | Critic has passed, or the third failure is reached | Checked on every step call and poll at or after 09:30 | The editor is told the draft is at risk, with the step it is on; the run continues |
| 10:00 | Draft with the editor | Recorded when the run enters `editor_review` | The miss is logged; the editor receives the draft as soon as the checks finish |

Checkpoint times apply only to scheduled report-day runs. A run started through `start_run`, a re-run or a held period, has no 10:00 deadline, and if it starts after 08:00 MYT its catch-up labels nothing, so any unlabelled mention is stated in the coverage and limits box. In Phase 1, before the critic exists, the 09:30 condition is that the draft is saved for hand checks.

A monthly run uses the same checkpoints on the first working day of the month.

### Daily execution

The daily execution prepares each active watch's new mentions so that report day starts with the period labelled ([System design](../02-system-design.md#the-daily-pipeline)). The `daily-cycle` workflow runs the collector and normaliser jobs itself; the orchestrator handles the two A2A steps and the batch queue.

1. **Open.** `open_run(daily)` records `d-<watch_id>-<yyyymmdd>`. Daily runs have no snapshot.
2. **Cut.** The workflow waits until every daily source has landed or 04:00 MYT, then reports the load window.
3. **Score.** `dispatch_task(score_mentions)` sends hygiene the day's mention id range.
4. **Embed.** The workflow runs the `embed` job, so each labelling request can find its nearest few-shot examples.
5. **Queue.** `dispatch_task(classify_batch)` puts the job in the [batch submission queue](#batch-submission-queue) and returns state `queued` until a slot frees; the A2A message is sent only then.
6. **Wait.** The task stays working while the batch job runs, within its 24-hour window; the classifier reports completion by push notification.
7. **Follow up.** If the artifact reports invalid requests or a failed job, the orchestrator queues a follow-up `classify_batch` for the same range in the retry class. The classifier resubmits invalid requests unchanged the first time and split into five requests of ten the second ([ADR 0008](../adr/0008-batch-labelling-50-per-request.md)). At most two follow-ups run per daily execution; anything still unlabelled waits for report-day catch-up.
8. **Close.** `close_run(completed)`.

On a watch's report day, the final day's job is usually still running at 07:00 MYT. `classify_catchup` cancels it and labels its mentions; the daily task then ends, its slot frees, and the daily execution closes as completed.

### Watch draft

A watch draft is the shortest run: one task and one write.

1. `start_run(watch_draft, watch_id, draft_config_version)` creates `wd-<watch_id>-v<version>` and starts a `watch-draft` execution.
2. `dispatch_task(draft_watch)` sends the watch builder the reference.
3. On completion, the orchestrator validates the draft config against the watch builder's output schema ([Watch builder](watch-builder.md)) and writes it to `ops.watches.draft_config` with `draft_source = 'watch_builder'`.
4. `close_run(drafted)`. The editor reviews and approves in the console; an admin activates. An invalid draft never reaches the editor.

### Batch submission queue

Vertex AI runs 4 concurrent batch requests per project by default ([Vertex AI batch for Claude][vertex-batch]), so the orchestrator keeps one queue for the prod project and submits daily labelling jobs through it ([System design](../02-system-design.md#staggering-batch-jobs-across-watches)).

| Rule | Behaviour |
| --- | --- |
| Capacity | At most 4 `classify_batch` tasks working at once. A slot is taken when the A2A message is sent and freed when the task ends. |
| Reserved slot | When 3 or more watches are active, one of the four slots takes only retry-class jobs (follow-ups after invalid requests or a failed job). With fewer active watches, any job takes any slot. |
| Order | The job whose watch has the earliest next report day goes first, so Sunday's jobs for Monday watches lead. Ties go to the retry class, then to the earlier enqueue time, then to `watch_id`. |
| Withdrawal | When a report run opens, the watch's daily job still waiting in the queue is withdrawn; catch-up labels those mentions through the standard API. |
| Catch-up | `classify_catchup` uses the standard API and takes no slot. |
| Isolation | Evaluation and bake-off jobs run in staging, a separate project with its own quota, and never enter this queue. |
| Alert | The platform engineer is told if a job is still waiting when the same watch's next daily job joins the queue, or at 07:00 MYT on its watch's report day ([R-23](../risk-register.md#operations)). |

Slot accounting runs in one Postgres transaction that locks the queue, so two step calls arriving together cannot both take the last slot. Three watches fit this pattern; a fourth needs a higher quota or further staggering ([Roadmap](../roadmap.md#after-phase-3-candidates-under-consideration)).

### Escalation rules

Every failure ends retried, stated as a gap, or escalated to a person; none is hidden ([System design](../02-system-design.md#failure-handling-and-recovery)). The orchestrator raises an escalation as a row in `ops.escalations`, which the editor console shows and turns into a link-only notification, and as an `escalation.raised` log event, which drives a Cloud Monitoring alert to the platform engineer. A notice carries the run, the step, the reason code and a console link, never comment text.

| Trigger | Detected in | Who is told | Effect on the run |
| --- | --- | --- | --- |
| A due watch is on drift hold | `due_watches` | Editor; audit log | No run opens; collection and labelling continue |
| A Meltwater export day is missing at the freeze | Completeness check in `open_run` | Editor at once; platform engineer | Run continues; the gap is stated, never filled |
| Another source-day has no data, or is below a quarter of its trailing 28-day median | Completeness check | Platform engineer; the editor through the coverage and limits box if the gap is confirmed | Run continues |
| Mentions still unlabelled after catch-up | `classify_catchup` artifact | Platform engineer; the editor through the coverage and limits box | Excluded from figures and stated |
| 09:30 MYT reached without a critic pass or a third failure | Any step call or poll | Editor, with the current step | Run continues |
| Final critic failure: a third failure, or `escalate_now` | `check_draft` artifact | Editor: the draft arrives marked as failed, with notes and failing numbers highlighted. On `escalate_now`, also the platform engineer at once: the findings pack does not match its snapshot | `editor_review` |
| A task fails after the orchestrator's retry | `dispatch_task` | Platform engineer; editor if a report-day checkpoint is at risk | `failed`; re-run from the snapshot |
| Reason `model_unavailable` | Failed task | Editor and platform engineer | As above. The orchestrator never swaps models; the platform engineer may switch to a fallback with a current gate pass ([Model rollback runbook](../runbooks/model-rollback.md)) |
| A task enters input-required | Push or poll | Editor | The orchestrator sends no answer; the task fails at its step timeout and follows the retry rule |
| A card is refused: unsigned, not in the registry, digest mismatch, or no mutual TLS | Dispatch | Platform engineer | Nothing is sent; counts as a failed attempt |
| A batch job waits past its slot | Queue | Platform engineer | Stays queued |
| A watch draft fails validation after retries | `draft_watch` artifact | Platform engineer; the admin sees the failed draft run in the console | Nothing reaches the editor |

### Idempotency and re-runs

Ids are deterministic, so every repeat finds the same run instead of making a new one ([Data model](../04-data-model.md#re-runs)).

| Repeat | What keeps it harmless |
| --- | --- |
| Workflows retries a step call | Each step checks recorded state first: `open_run` on a frozen run returns the frozen pins; `dispatch_task(send)` with a known message id returns the existing dispatch; `close_run` on a closed run returns its final state |
| Duplicate or late push notification | Matched to its dispatch by task id; a push for a task already final is logged and ignored |
| An agent receives the same message twice | The message id `<run_id>/<skill>/<dispatch sequence>/<attempt>` is the same, and the agent returns the existing task |
| Two executions for one run | The run records its owning execution; a second `open_run` from another execution is refused while the first is active, and `start_run` returns the active one |
| Re-run of a failed report run | Same `run_id` and `snapshot_id`; `attempt` goes up by one. A sealed run is never re-frozen. A frozen, unsealed run takes `ingest_hwm` and every pin from its `frozen` row, finishes catch-up and the period-wide pass, then seals. Steps whose outputs exist (a valid findings pack, a passed draft) are skipped; new drafts are new versions |
| Re-run of an approved run | Refused. A correction after approval is a new report version through the editor |
| Re-run of a daily execution | Same `d-` id; the classifier's job id is recorded against it, so a retried step polls the existing job instead of submitting another |

Metrics are deterministic and the bootstrap is seeded from `snapshot_id`, so a re-run from the same snapshot gives the same figures.

### Run records

The orchestrator keeps its live state in four tables in the Cloud SQL `ops` schema; the warehouse's `psi.runs` and `psi.snapshots` remain the permanent record of report runs.

```sql
CREATE TABLE ops.run_control (            -- one row per run of any kind
  run_id               text PRIMARY KEY,  -- r-, d- or wd- id; equals contextId
  kind                 text        NOT NULL CHECK (kind IN ('report', 'daily', 'watch_draft')),
  watch_id             text        NOT NULL,
  attempt              int         NOT NULL DEFAULT 1,
  state                text        NOT NULL,  -- psi.runs states, or completed / drafted
  current_step         text,
  snapshot_id          text,
  cycle                int,                   -- 1 + editor send-backs
  critic_round         int CHECK (critic_round BETWEEN 0 AND 2),
  workflow_execution   text        NOT NULL,  -- owning execution
  config_version       int         NOT NULL,  -- orchestrator config
  checkpoints          jsonb       NOT NULL DEFAULT '{}',
  updated_at           timestamptz NOT NULL
);

CREATE TABLE ops.a2a_tasks (              -- one row per dispatch attempt
  dispatch_id   text PRIMARY KEY,         -- the message id
  run_id        text        NOT NULL REFERENCES ops.run_control (run_id),
  step          text        NOT NULL,
  agent         text        NOT NULL,     -- service name
  skill         text        NOT NULL,
  task_attempt  int         NOT NULL CHECK (task_attempt IN (1, 2)),  -- 2 = orchestrator retry
  task_id       text,                     -- assigned by the agent once sent
  state         text        NOT NULL CHECK (state IN
                  ('queued', 'working', 'input-required', 'completed', 'failed')),
  reason        text,                     -- failure reason code
  input         jsonb       NOT NULL,     -- references only
  artifact      jsonb,                    -- validated, references only
  callback_url  text        NOT NULL,
  deadline_at   timestamptz,
  created_at    timestamptz NOT NULL DEFAULT now(),
  ended_at      timestamptz
);

CREATE TABLE ops.batch_queue (
  dispatch_id      text PRIMARY KEY REFERENCES ops.a2a_tasks (dispatch_id),
  watch_id         text        NOT NULL,
  job_class        text        NOT NULL CHECK (job_class IN ('daily', 'retry')),
  next_report_day  date        NOT NULL,
  state            text        NOT NULL CHECK (state IN ('waiting', 'running', 'done', 'withdrawn')),
  enqueued_at      timestamptz NOT NULL,
  started_at       timestamptz,
  ended_at         timestamptz
);

CREATE TABLE ops.escalations (
  escalation_id  bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  run_id         text        NOT NULL,
  watch_id       text        NOT NULL,
  step           text,
  reason         text        NOT NULL,   -- code, e.g. drift_hold, meltwater_gap, at_risk_0930
  audience       text        NOT NULL CHECK (audience IN ('editor', 'platform_engineer', 'both')),
  raised_at      timestamptz NOT NULL DEFAULT now(),
  closed_at      timestamptz             -- set when the run's outcome settles it
);
```

No column holds comment text, a handle or an `author_hash`; `input` and `artifact` pass the same reference-only schemas as the messages.

## Prompt outline

**None.** The orchestrator has no prompt, because it has no model. Its equivalent is the step list per kind of run, which is code in git: the `report-run`, `daily-cycle` and `watch-draft` workflow definitions, the orchestrator's transition table for report runs, and the configuration file above. A change to any of them is a reviewed release with tests, never a prompt edit ([ADR 0007](../adr/0007-deterministic-orchestrator-and-hygiene.md)).

## Output validation

The orchestrator validates in both directions, because it is the point every artifact passes through.

| What | Check | On failure |
| --- | --- | --- |
| Every artifact a specialist returns | Against the skill's output schema in the agent's spec, with no additional properties, so comment text cannot pass | Treated as a failed task with reason `schema_invalid`, which takes the orchestrator's one retry |
| References in an artifact | Each id belongs to this run: `snapshot_id` matches the run's snapshot; a draft or findings version exists (`get_draft` for drafts); a mention id range lies inside the run's period | Failed task, reason `bad_reference` |
| Push notifications | Arrive over mutual TLS from the agent's service account, carry the per-task token the orchestrator set, and match a recorded dispatch; the orchestrator then re-reads the task with a get-task call before acting | Refused and logged; the next poll reads the true state |
| Its own artifacts (`start_run`, `run_status`) | Against the output schemas above before they are returned | Internal error; never returned in part |
| Step calls from Cloud Workflows | Request body against the step's schema; caller is the workflow service account | HTTP 400 or 403, logged |
| A watch draft before it is written to `ops.watches` | The watch builder's draft config schema | Never written; escalated |

## Failure modes

Failures of the orchestrator's own machinery; failures of the work it controls are routed by the [escalation rules](#escalation-rules).

| Failure | Detection | Behaviour | Who is told |
| --- | --- | --- | --- |
| Orchestrator instance crashes mid-step | Workflows sees a 5xx or a timeout on the step call | Workflows retries the call; state is in `ops`, so the step resumes where it stopped | Platform engineer if retries run out |
| Cloud SQL `ops` unavailable | Step calls fail | Same; no step proceeds without recorded state | Platform engineer |
| `warehouse` server unavailable at freeze or seal | Tool error | Workflows retries `open_run`; a seal failure fails the `build_findings` send, which retries | Platform engineer; editor if 09:30 is at risk |
| Push notification lost | No callback before `wait_until` | The next poll reads the task state | None; counted in metrics |
| Push from an unexpected caller, or with a wrong token | Validation | Refused | Platform engineer if repeated |
| Specialist unreachable | Send fails or times out | Counts as a failed attempt; one orchestrator retry, then escalation | As the escalation rules say |
| Card refused | Registry check | Nothing sent; escalation | Platform engineer |
| Seal attempted while a period-writing task is still open | Run record shows an open `classify_catchup`, `score_mentions` or `score_period` | Seal waits; the `build_findings` send returns a `wait_until` instead of sending | None, unless 09:30 is reached |
| Workflow execution cancelled or lost | `run_status` shows no active execution for an open run | The run stays as recorded; an admin re-runs it from the console with `start_run` | Platform engineer |
| Watch paused or retired between `due_watches` and `open_run` | `open_run` reads `ops.watches` | No run opens; execution ends | Logged |
| Watch config approved mid-run | Not a failure | The run keeps the version its snapshot pinned | Nobody |
| Clock or date error around midnight or month end | Not expected: all dates are computed in code as MYT (UTC+8, no daylight saving) and tested | Not applicable | Not applicable |

## Observability

Every log line, tool call and A2A call the orchestrator makes carries `run_id`, and its metrics show whether runs reach the editor on time ([SLOs and observability](../12-slos-and-observability.md)).

**Metrics.** Emitted to Cloud Monitoring under `psi/orchestrator/`. Labels are `watch_id`, `kind`, `skill`, `step`, `reason` and `checkpoint` as relevant; `run_id` is never a metric label, to keep cardinality bounded, and is found through logs instead.

| Metric | Type | What it shows |
| --- | --- | --- |
| `run_state_transitions` | Counter | Runs entering each state |
| `draft_ready_minutes` | Distribution | Minutes from 07:00 MYT to `editor_review`, per watch |
| `checkpoint_missed` | Counter | Missed 08:00, 09:30 or 10:00 checkpoints |
| `step_duration_seconds` | Distribution | Time per step and skill, for tuning step timeouts |
| `task_attempts` | Counter | Dispatches by skill and attempt (1 or 2) |
| `task_failures` | Counter | Failed tasks by skill and reason code |
| `critic_rounds` | Distribution | Critic rounds per run (1 to 3) |
| `send_backs` | Counter | Editor send-backs per watch ([R-29](../risk-register.md#people)) |
| `batch_slots_in_use` | Gauge | Running batch jobs, out of 4 |
| `batch_queue_depth` | Gauge | Jobs waiting, by class |
| `batch_queue_wait_seconds` | Distribution | Time from enqueue to submission |
| `catchup_unlabelled` | Gauge | Mentions left unlabelled after catch-up, per run |
| `escalations` | Counter | Escalations by reason and audience |
| `card_refusals` | Counter | Cards refused by the registry, by reason |
| `push_missed` | Counter | Final states found by poll rather than push |

**Logs.** Structured JSON events: `step.called`, `run.state`, `task.dispatched`, `task.state`, `task.retry`, `queue.enqueued`, `queue.submitted`, `queue.withdrawn`, `checkpoint.met`, `checkpoint.missed`, `escalation.raised`, `card.refused`. Each carries `run_id`, `watch_id`, `attempt`, `step`, `dispatch_id`, `task_id`, `skill`, state, reason and latency. None carries text beyond codes.

**Alerts.** Any `escalation.raised` for the platform engineer; `checkpoint_missed` for 09:30 or 10:00; a batch job waiting past its slot; any card refusal; and any model call attributed to the orchestrator in the audit log, which must stay at zero ([ADR 0007](../adr/0007-deterministic-orchestrator-and-hygiene.md)).

## Security and privacy

The orchestrator can start and steer every run, so its identity is narrow and its inputs are references only.

| Control | How |
| --- | --- |
| Identity | One service account. Grants: Cloud Run invoker on the six specialists; the five MCP tools above; read and write on its `ops` tables, read on `ops.watches` and the working-day calendar, and write on `ops.watches.draft_config`; permission to start executions of, and send callbacks to, the three PSI workflows; insert on `ops.audit_log` |
| Denied | No Vertex AI role, no BigQuery or Cloud Storage role, no Secret Manager access, no grant on any tool that returns comment text |
| Who may call it | A2A: the editor console's service account only. Step interface: the Cloud Workflows service account only. Push endpoint: the six specialists' service accounts only, with a per-task token. All over mutual TLS with internal ingress |
| References only | Messages and artifacts validate against schemas that admit ids and versions only ([ADR 0006](../adr/0006-a2a-between-agents-mcp-for-tools.md)); its tables and logs hold no comment text |
| Human sign-off | It never approves or releases; every path to `approved` needs the editor's callback and an approved version in the report store ([FR-15](../01-prd.md#fr-15-approve-edit-or-send-back-every-report)) |
| Red lines | It offers no operation on authors and accepts no `author_hash`; nothing it does can list or profile a member of the public ([ADR 0009](../adr/0009-aggregate-only-reporting.md)) |

### Card registry

The orchestrator calls only agents whose signed cards are in its registry: a versioned file deployed with the orchestrator, so adding or changing an agent is a reviewed release.

```yaml
# card registry entry (illustrative; one per specialist)
registry_version: 1
agents:
  - name: classifier
    url: https://classifier.internal/a2a
    protocol_version: "1.0"
    card_version: 0.1.0
    card_sha256: <digest of the signed card as deployed>
    signing_key: <key id of the deploy signing key>
    service_account: <classifier service account>
    skills: [classify_batch, classify_catchup]
```

1. Before the first task to an agent, each orchestrator instance fetches the card from `/.well-known/agent-card.json` over mutual TLS ([AAIF][aaif]).
2. It verifies the card's signature with the registered key, checks the digest, the protocol version and the URL, and checks that the skill it is about to call is on both the card and the registry entry.
3. Any mismatch refuses the dispatch and raises an escalation; there is no fallback to an unverified card.

The repository copies of the cards in [`cards/`](cards/) are unsigned; signatures are added at deploy. The orchestrator's own card is [cards/orchestrator.json](cards/orchestrator.json), signed the same way, and the console verifies it before calling.

## Testing

The orchestrator is code with no model, so it is tested like code: every branch has a test, and whole runs are replayed.

| Test | What it proves | Where |
| --- | --- | --- |
| Transition table tests | Every state and every outcome code leads to the documented next state, including round counting (third failure to the editor) and send-back cycles | Unit, every build |
| Queue tests | The 4-slot limit, the reserved retry slot from 3 active watches, ordering by next report day, withdrawal at run open, and no double booking under concurrent step calls | Unit and property-based, every build |
| Date tests | MYT report days, period bounds, the first working day of the month with public holidays, runs that cross midnight | Unit, every build |
| Recorded-fixture tests | Recorded A2A artifacts and push notifications from Phase 1, replayed against agent stubs; the same fixtures rerun unchanged against the Phase 2 services ([Roadmap](../roadmap.md#what-carries-across-phases)) | dev |
| Workflow replay | The real workflow definitions run against the orchestrator with a controlled clock through scripted report days: on time; batch job still running at 07:00; catch-up stopped at 08:00; three critic failures; 09:30 warning; send-back; edit re-check; task failure and re-run | dev, before every release |
| Re-run test | A re-run of a past run from its snapshot takes the same steps and gives figures that match 100% ([NFR-8](../01-prd.md#nfr-8-recoverability)) | staging |
| Trust tests | The orchestrator refuses an unsigned card, an unregistered card, a changed card and a connection without mutual TLS, and refuses pushes from other callers ([ADR 0006](../adr/0006-a2a-between-agents-mcp-for-tools.md)) | staging, every release |
| Reference-only test | Any artifact or message with a field outside its schema, including any comment text, fails | Unit, every build |
| Report-day rehearsal | A full Monday in staging, run by a second person from the [report-day runbook](../runbooks/report-day.md) before go-live ([R-28](../risk-register.md#people)) | staging |

## Related documents

- [Agents overview](README.md): shared conventions and the spec template
- Specialist specs: [watch builder](watch-builder.md), [hygiene](hygiene.md), [classifier](classifier.md), [analyst](analyst.md), [writer](writer.md), [critic](critic.md)
- [PRD](../01-prd.md): FR-11, FR-15, FR-16, NFR-2, NFR-8, NFR-9
- [System design](../02-system-design.md): report-day run, step deadlines, failure handling, batch staggering
- [Architecture](../03-architecture.md): workflows, step interface, MCP access matrix, sequences
- [Data model](../04-data-model.md): identifiers, `runs`, `snapshots`, re-runs
- [MCP tools](../05-mcp-tools.md), [SLOs and observability](../12-slos-and-observability.md), [Security and threat model](../11-security-and-threat-model.md)
- ADRs: [0006](../adr/0006-a2a-between-agents-mcp-for-tools.md), [0007](../adr/0007-deterministic-orchestrator-and-hygiene.md), [0008](../adr/0008-batch-labelling-50-per-request.md), [0009](../adr/0009-aggregate-only-reporting.md)
- Runbooks: [Report day](../runbooks/report-day.md), [Batch job failure](../runbooks/batch-job-failure.md), [Meltwater outage](../runbooks/meltwater-outage.md), [Model rollback](../runbooks/model-rollback.md)
- [Risk register](../risk-register.md): R-04, R-20, R-23, R-25, R-28, R-29

## Sources

- [A2A v1.0 builder's guide (AAIF)][aaif]
- [A2A overview (PPC Land)][ppc]
- [Vertex AI batch for Claude][vertex-batch]
- [Deploy A2A agents to Cloud Run][cr-a2a]

[aaif]: https://aaif.io/blog/a2a-v1-0-a-builder-s-guide-part-1-discovery-tasks-and-clients
[ppc]: https://ppc.land/agent2agent-protocol-a2a/
[vertex-batch]: https://docs.cloud.google.com/vertex-ai/generative-ai/docs/partner-models/claude/batch
[cr-a2a]: https://docs.cloud.google.com/run/docs/deploy-a2a-agents
