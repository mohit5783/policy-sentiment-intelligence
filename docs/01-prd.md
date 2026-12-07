# Product requirements: Policy Sentiment Intelligence

*Status: Development in progress · Not yet deployed · Deployment plan complete · Last updated: December 2026*

Policy Sentiment Intelligence (PSI) gives a Malaysian public-sector client a weekly or monthly sentiment report on each government policy it chooses to track. It reads every public mention from licensed and official sources in Malay, English, Chinese and Tamil, computes every figure in code from a frozen snapshot, and puts a machine-checked draft in front of a human editor by 10:00 MYT on report day. Nothing reaches the client without the editor's approval, and no part of PSI can list, profile or look up a member of the public.

## Contents

- [Problem and context](#problem-and-context)
- [Users and stakeholders](#users-and-stakeholders)
- [Goals and non-goals](#goals-and-non-goals)
- [Functional requirements](#functional-requirements)
- [Report specification](#report-specification)
- [Non-functional requirements](#non-functional-requirements)
- [Success measures](#success-measures)
- [Assumptions and dependencies](#assumptions-and-dependencies)
- [Release plan](#release-plan)
- [Related documents](#related-documents)
- [Sources](#sources)

## Problem and context

The client needs a dependable read of public opinion on a chosen policy, on a fixed cadence, where every number can be defended and no individual is ever profiled. The client decides which policies get a report; PSI turns each one into a repeatable weekly or monthly briefing.

### Current state

Today the client's reports are produced from Meltwater dashboard searches and exported files, with analysis and writing done outside Meltwater. PSI keeps Meltwater as the licensed source of public social and news data, collects from it through the Meltwater API, and computes every figure with tested queries over one warehouse.

### What makes the problem hard

| Challenge | What it means for PSI |
| --- | --- |
| Volume | The planning volume is 100,000 mentions a week per watch (sensitivity: 25,000 and 400,000). PSI labels every mention, not a sample. |
| Language | Comments mix Malay, English, Chinese and Tamil, often switching mid-sentence (Manglish), with slang and sarcasm. Illustrative, invented example: "Bagus la tu, tunggu 3 jam kat pam" reads as praise but is sarcasm about pump queues. |
| Fine splits | The client reads sentiment by aspect, platform and language. A sample is too thin for those cuts (see below). |
| Two targets of opinion | A comment can back the policy and attack the government. PSI labels `stance_policy` and `stance_govt` separately and never merges them. |
| Noise | Bots, spam, copy-paste waves and coordinated bursts distort raw counts. PSI scores and sets them aside before any model sees them, and states the share removed. |
| Defensibility | Every figure must be recomputable, every quote must exist, and nobody quoted may be identifiable. |

### Why every mention is labelled

A hand-labelled weekly sample is precise overall but too thin for the cuts the client reads. For a random sample of 2,000 mentions a week (planning figures; 95% confidence, simple random sample, 50% share):

| Cut of the weekly sample | Mentions per cell | Margin of error (95%) |
| --- | --- | --- |
| Overall | 2,000 | ±2.2 points |
| Per day | 286 | ±5.8 points |
| Per aspect | 333 | ±5.4 points |
| Aspect by language | 83 | ±10.7 points |
| Aspect by language by platform | 17 | ±24.0 points |

Labelling every mention at the planning volume leaves about 667 mentions even in the finest cut (±3.8 points of sampling error). These margins cover sampling error only; labelling error is measured separately against the gold set (see [Evaluation plan](07-evaluation-plan.md)).

Labelling every mention by hand would take about 56 people per watch at the planning volume, about RM 302,400 a month. PSI's planning cost for one watch is about RM 34,200 a month, its own team of four included (a small per-item cost for Chinese and Tamil annotation is excluded). Both are planning figures; the basis is in [Token economics](09-token-economics.md).

## Users and stakeholders

PSI has one product, the approved report, and one human gate, the editor. Every other role exists to make that report correct, on time and safe to read.

| Who | Role in PSI | What they need from PSI |
| --- | --- | --- |
| Client policy team | Reads the approved report; decides which policies get a watch | A short briefing on a fixed cadence; headlines in house style; figures it can defend; a plain statement of coverage and limits |
| Client media team | Tags the client's own posts for each watch (for example `tag:fuel_subsidy`) | Reaction to the client's own posts reported beside public reaction |
| Editor | The one human who approves every report and every new or changed watch; not an agent | A checked draft by 10:00 MYT with the critic's notes; approve, edit or send back in the editor console; corrections that carry forward through watch memory |
| Analysts (people with the SSO role `analyst`; not the analyst agent) | Help the editor read drafts and the evidence behind them | Read access to drafts, findings packs, aggregate metrics and the quoted mentions behind a figure; nothing that identifies a person |
| Admins | Change watches and manage roles | Watch lifecycle controls that record the editor's approval; role management; the audit log |
| Gold-set annotators | Two part-time annotators label Malay and English items independently, two contracted native speakers each label Chinese and Tamil items, and a senior adjudicator settles disagreements | Clear label definitions ([Annotation guidelines](08-annotation-guidelines.md)); a queue of editor corrections and low-confidence items; the weekly drift-check sample |
| Platform engineer | Runs, releases and repairs PSI | Run status by `run_id`; the ability to re-run a failed run from its snapshot; release-gate results; runbooks; token cost per watch |
| Counsel, the client and JDN | Approve go-live: counsel signs off the legal review; the client and JDN approve residency in writing | A clear account of what data PSI holds, where it is held, for how long, and how authors are de-identified |

## Goals and non-goals

PSI succeeds when the client gets a dependable, traceable briefing on time for every policy it tracks, without any person being watched.

### Goals

| Goal | Met by |
| --- | --- |
| G1. Track any policy the client names as a watch, with its own keywords, sources, aspects and cadence (weekly or monthly) | FR-1 to FR-4, FR-11 |
| G2. Cover public posts and comments on social platforms, news coverage, and comments on the client's own accounts, from licensed and official sources only | FR-5 to FR-7, NFR-10 |
| G3. Read Malay, English, Chinese and Tamil, including Manglish code-switching, slang and sarcasm, at or above the human ceiling | FR-9, FR-10, NFR-1 |
| G4. Report overall and per-aspect sentiment, change from the previous period, platform and language splits, drivers behind each shift, and representative quotes without names, with eight headline variants in house style | FR-13, [Report specification](#report-specification) |
| G5. Tie every figure to a frozen snapshot, and machine-check every number and quote before the editor sees it | FR-12, FR-14, FR-16, NFR-3 |
| G6. Have the weekly draft with the editor by 10:00 MYT on report day | FR-11, NFR-2 |
| G7. Report in aggregate only, with a human editor approving every report | FR-15, FR-18, NFR-4 |

### Non-goals

- **No monitoring or profiling of individuals.** PSI has no list, profile or search of members of the public and no feature that answers "who said this". Authors exist only as salted hashes, used to score bots and to spread evidence across accounts.
- **No posting, replying, reporting or flagging on any platform.** PSI only reads.
- **No prediction of votes or election outcomes.** Online comment is not the whole population and says nothing about voting intention; every report says so.
- **No attribution of campaigns.** Reports state the share set aside as likely bots or coordinated activity, never who ran a campaign.
- **No scraping.** Licensed and official data only ([ADR 0001](adr/0001-licensed-and-official-data-only.md)).
- **No private messages or closed groups.** PSI reads public posts and public comments, including those on the client's own posts.
- **No real-time public dashboard.** The approved report is the product. Spike alerts to editors arrive in Phase 3 only, and nothing is published without the editor.
- **No automatic publication.** No report or headline reaches the client without editor approval.
- **No choice of what to track.** The client decides which policies get a watch.

## Functional requirements

Each requirement has a statement and acceptance criteria that a test or a review can check. Unless marked, a requirement is part of the end-to-end watch; markers show capabilities the delivery plan places in Phase 2 or Phase 3.

### Watch lifecycle

A watch is one tracked policy: a keyword set in four languages, sources, aspects, cadence and a report template. The example used across these documents is the watch for a national fuel-subsidy programme:

```yaml
watch: fuel_subsidy
cadence: weekly          # or monthly, set per policy
languages: [ms, en, zh, ta]
meltwater_search_id: <saved search id>
keywords:
  ms: ["subsidi minyak", "subsidi bahan api", "harga minyak", "subsidi petrol"]
  en: ["fuel subsidy", "petrol subsidy", "fuel price"]
owned_posts: tag:fuel_subsidy   # client posts tagged by its media team
aspects: [price, allowance, eligibility, access, leakage, fiscal_savings]
report_template: weekly_briefing_v1
```

The example shows the Malay and English keyword lists; a complete watch carries a list for every language in `languages`.

```mermaid
stateDiagram-v2
    [*] --> Draft: client names a policy
    Draft --> Active: editor approves, admin activates
    Draft --> [*]: editor rejects
    Active --> Paused: admin pauses
    Paused --> Active: admin resumes
    Active --> Retired: admin retires
    Paused --> Retired: admin retires
    Retired --> [*]
```

Notice that every path into `Active` passes the editor, and only admins move a watch between states.

#### FR-1 Create a watch (watch builder: Phase 2)

When the client names a policy, an admin opens a watch in `draft` and sets its cadence and report template. The watch builder drafts the rest: keywords in Malay, English, Chinese and Tamil, aspects, and the Boolean query for the watch's Meltwater saved search, using the policy knowledge base and the Meltwater MCP server. The editor approves or rejects the draft; an admin activates an approved watch.

Acceptance criteria:
- A watch cannot enter `active` without a recorded editor approval (editor, time, config version).
- An approved config has a keyword list for every language in `languages`, a non-empty `aspects` list, `cadence` set to `weekly` or `monthly`, a `report_template`, and exactly one `meltwater_search_id`.
- The watch builder's draft is schema-validated before the editor sees it.
- The watch builder may draft a saved search; the recurring export starts only when the watch becomes `active`.
- Until the watch builder arrives in Phase 2, a watch config is drafted by hand and passes the same approval.
- Before a new watch's first live report, annotators label 300 comments for its aspects (150 to the few-shot pool, 150 to the held-out set) with the same two-annotator-plus-adjudicator protocol, and the watch's aspect macro-F1 is measured on its own held-out items.

#### FR-2 Edit a watch

Only admins change a watch. A change to keywords, sources, aspects, cadence or template creates a new config version and takes effect only after editor approval.

Acceptance criteria:
- Every change creates a new config version that records who made it, when, what changed, and the editor's approval.
- Every run records the config version it used in its snapshot.
- A change to keywords or aspects inside a reporting period is stated in that report's coverage and limits box, and the change from the previous period for an affected aspect is marked not comparable.
- Editors and analysts cannot change a watch; editors approve changes.

#### FR-3 Pause and resume a watch

An admin can pause an active watch. A paused watch collects nothing and opens no report runs; resuming restores both from the next scheduled cycle.

Acceptance criteria:
- The audit log shows no collector call and no run for a watch while it is paused.
- The first report after resuming states the paused days as a data gap in its coverage and limits box.
- A drift hold (FR-10) is different: it stops that watch's report while collection and labelling continue.

#### FR-4 Retire a watch

An admin retires a watch the client no longer needs. Retiring stops collection and report runs for good and disables the watch's recurring Meltwater export.

Acceptance criteria:
- A retired watch cannot be reactivated; tracking the policy again means a new watch through FR-1.
- Approved reports, snapshots and audit records stay readable to authorised roles for as long as retention allows.
- Raw and normalised data are kept or deleted according to the Meltwater licence, each platform's terms and the retention periods counsel sets.

### Ingestion

#### FR-5 Collect from every source on its cadence

Collectors pull each active watch's data from every source below. Collectors are plain code, not agents.

| Source | Gives | Access path | Cadence |
| --- | --- | --- | --- |
| Meltwater Listening | Public social mentions and news, with reach and engagement | Meltwater API recurring export per saved search (one saved search per watch) | Daily |
| Meltwater streaming (Phase 3) | Mentions as they arrive | Webhook into the ingest service | Real time, spike alerts only (FR-20) |
| Client owned accounts | Every comment and reaction on the client's posts, reaction breakdown, insights | Meta Graph API, YouTube Data API, X owned reads | Every 6 hours |
| YouTube public | Comments on news channels' videos about the policy | YouTube Data API | Daily |
| X | Extra depth where Meltwater's X coverage is thin | X API Enterprise | Daily |
| Policy facts | Policy text and dated changes | Ministry releases, the programme's official portal, Hansard, Bernama | On change (FR-7) |

Acceptance criteria:
- Meltwater data arrives by recurring export, not search; Meltwater recommends export for large pulls ([Meltwater listening overview](https://developer.meltwater.com/guides/listening/overview)).
- Owned-account pulls cover every post carrying the watch's `owned_posts` tag and include every comment and reaction, the reaction breakdown and post insights.
- Every collector call is logged with its watch and day. A failed pull is retried; a pull still missing on report day appears as a data gap (FR-11).
- No collector reads a source outside this table.

#### FR-6 Ingest every source through one path

Every payload lands unchanged in the raw bucket; a normaliser maps it to the mention schema; duplicates are dropped by platform post id and URL.

Acceptance criteria:
- Raw payloads are write-once; none is edited, and none is deleted except under the retention rules.
- Each mention row links back to the raw payload it came from.
- Each mention row carries `mention_id`, `watch_id`, `source`, `platform`, `url`, `parent_id`, `published_at` (MYT), `lang`, `text`, `author_hash`, `author_signals`, `engagement` and `is_owned` ([Data model](04-data-model.md)).
- No handle or display name is stored; `author_hash` is a salted hash, and `author_signals` (account age, follower bucket, posting rate) is used only for bot scoring.
- Two payloads with the same platform post id or URL produce one mention, including a mention that arrives from both Meltwater and the X API.
- Re-running the normaliser over the same payloads produces the same mention rows.

#### FR-7 Keep policy facts and a dated event timeline

The policy knowledge base holds each watch's official texts and a timeline of dated policy events, updated whenever an official source changes.

Acceptance criteria:
- Every event row has a date, a description and a reference to its official source.
- A spike in a report is tied only to an event in this timeline or to news coverage in the snapshot.
- Every claim about the policy in a report matches the knowledge base (checked under FR-14).

#### FR-8 Set aside noise before any model

Hygiene scores each new mention for bots, spam, duplicates and coordinated bursts with rules and statistics only. Duplicates, likely bots and off-topic matches are set aside before labelling. On report day hygiene makes a period-wide pass, because coordinated bursts show only across days.

Acceptance criteria:
- Hygiene uses no LLM ([ADR 0007](adr/0007-deterministic-orchestrator-and-hygiene.md)).
- Every mention carries a `bot_score` from 0 to 1.
- Bot signals are account age, posting rate, near-identical text across accounts within minutes, and bursts at odd hours.
- The share set aside is a named metric and appears in every coverage and limits box.
- No output names, or implies, who ran a campaign.

### Labelling

#### FR-9 Label every retained mention

The classifier labels each retained mention for sentiment, aspects, stance, emotion and sarcasm, in Malay, English, Chinese and Tamil, including Manglish. It works 50 mentions per request and submits each day's mentions as one Vertex AI batch job ([ADR 0008](adr/0008-batch-labelling-50-per-request.md)).

| Field | Content |
| --- | --- |
| `sentiment` | Score from −1 to +1 and a label: negative, neutral or positive |
| `aspects` | The watch's aspects mentioned, each with its own sentiment |
| `stance_policy`, `stance_govt` | Position on the policy and, separately, on the government |
| `emotion` | anger, worry, relief, approval, mockery or none |
| `sarcasm` | Flag, because sarcasm flips the literal sentiment |
| `bot_score` | 0 to 1, from hygiene |
| `confidence`, `model_version`, `prompt_version` | So every label traces to the model and prompt that made it |

Acceptance criteria:
- There is one classification row per mention per model version; no mention is labelled twice by the same version.
- Every classifier output is schema-validated before it is written; an invalid output is retried or flagged, never written in part.
- `stance_policy` and `stance_govt` stay separate in every table and metric.
- On report day, final-day mentions still in a batch are labelled through the standard API, so every retained mention in the snapshot has a label from the current model version before the analyst starts, except any that catch-up cannot finish by 08:00 MYT, which are excluded and stated in the coverage and limits box.
- Labelling meets the release gate (NFR-1).

#### FR-10 Check labelling drift every week

Each week a person labels 100 random classified mentions for each watch. If agreement falls more than 0.05 below the gate score, that watch's report is held until fixed.

Acceptance criteria:
- The sample is drawn at random from the week's classified mentions.
- A hold is written to the audit log and the editor is told; collection and labelling continue.
- The hold lifts only when the fix (a new model, prompt or glossary) passes the release gate.

### Reports

```mermaid
stateDiagram-v2
    [*] --> Drafting: run opens, snapshot frozen
    Drafting --> Checking: writer saves draft
    Checking --> Drafting: critic returns fixes, max two rounds
    Checking --> EditorReview: critic passes
    Checking --> EditorReview: third failure, with critic notes
    EditorReview --> Approved: editor approves or edits
    EditorReview --> Drafting: editor sends back with notes
    Approved --> [*]
```

Notice that every path to `Approved` goes through the editor, and the snapshot never changes inside a run.

#### FR-11 Run reports on each watch's cadence

The orchestrator opens one run per watch per report day, identified by `run_id`, and freezes a snapshot: the period and the version of every table the run reads. A weekly watch's run opens at 07:00 MYT on Monday and covers the seven days ending Sunday 23:59 MYT. A monthly watch (Phase 3) runs on the first working day of the month: its run opens at 07:00 MYT, covers the previous calendar month, adds month-on-month trend lines, and its checked draft reaches the editor by 10:00 MYT.

Acceptance criteria:
- There is exactly one run per watch per report day; a re-run reuses the same `run_id` and `snapshot_id`.
- A completeness check confirms that every source landed for every day of the period. A gap is never filled silently; it is stated in the report.
- The orchestrator retries failed tasks and escalates to the editor when the run cannot finish its checks in time; it never skips a check to meet the deadline.

#### FR-12 Compute every figure with named metrics

Every figure in a report comes from a named metric run over the warehouse for the run's snapshot. Retrieval supplies evidence and quotes; it never counts, and no LLM computes a number ([ADR 0005](adr/0005-rag-never-counts.md)).

Acceptance criteria:
- Every figure in the findings pack carries its metric name, `metric_version`, parameters and `snapshot_id`.
- Net sentiment uses the weighting in the [Report specification](#report-specification), and the unweighted figure is reported beside it.
- The writer receives only the findings pack, the template, the style guide, the policy facts and watch memory, and past approved reports; it never sees raw comments.

#### FR-13 Produce the report content

Each run produces a briefing that follows the [Report specification](#report-specification), drafted by the writer from the analyst's findings pack.

Acceptance criteria:
- Every section in the specification is present; a section with no data says so rather than being dropped.
- There are eight headline variants; each states the dominant sentiment, and none contains an em dash.
- No quote carries a name, a handle or an identifying detail.

#### FR-14 Machine-check every draft (critic: Phase 2)

The critic checks every number against the snapshot, every claim against the policy knowledge base, every quote against its `mention_id`, and that no person is identifiable. Failures go back to the writer at most twice; a third failure goes to the editor with the critic's notes.

Acceptance criteria:
- A draft passes only if 100% of its numbers match a recomputation from the snapshot, 100% of its quotes are found by `mention_id`, and none of its quotes is identifiable.
- The critic removes any quote that would identify its writer, for example one naming a workplace, showing a plate number, or linking a photo with a face.
- The editor sees the critic's result with every draft.
- In Phase 1, before the critic exists, reports are checked by hand against the same criteria.

#### FR-15 Approve, edit or send back every report

The editor approves, edits or sends back every draft. Nothing reaches the client without approval.

Acceptance criteria:
- An approval records the editor, the time, the chosen headline and the final text; the approved report is stored with its `snapshot_id`.
- An edit is stored as a new report version; every earlier draft is kept.
- An edit that changes a figure or a quote is re-checked against the snapshot before the approval completes.
- A send-back carries the editor's notes and starts a new writer and critic cycle on the same snapshot, with the same two-round limit.
- Every send-back and edit is logged per watch.
- The editor releases the approved report to the client's policy team as a PDF from the editor console. The console shares it with named client recipients through a sign-in-required link that expires after 30 days, and every view and download is logged. No report is sent as an email attachment.

#### FR-16 Trace every figure to its snapshot

Every number in an approved report traces to a `snapshot_id` and can be recomputed later with the same result.

Acceptance criteria:
- The report shows its watch, period, `run_id` and `snapshot_id`.
- Recomputing any figure from the snapshot gives the value in the report.
- Every quote resolves to its `mention_id` in the snapshot.
- Every classification row behind a figure carries its `model_version` and `prompt_version`.

#### FR-17 Feed corrections back

The editor's corrections flow back: relabelled comments join the gold set, and standing corrections join the watch memory, which goes into every context packet for that watch.

Acceptance criteria:
- The editor can mark a correction as standing; it appears in the watch memory from the next run of that watch.
- Relabelled comments join the gold set through the procedure in the [Evaluation plan](07-evaluation-plan.md); held-out test items are never used as few-shot examples.
- Editor corrections and low-confidence items together supply about 100 new labels a week.

### Access, audit and alerts

#### FR-18 Enforce roles

People sign in with SSO and hold one of four roles: editor, analyst, admin or annotator. The editor console sits behind Identity-Aware Proxy.

| Capability | Editor | Analyst | Admin | Annotator |
| --- | --- | --- | --- | --- |
| Read drafts, findings packs and aggregate metrics | Yes | Yes | Yes | No |
| Read a quoted mention by `mention_id` (its text, labels and `author_hash`; never a name or handle) | Yes | Yes | No | No |
| Approve, edit or send back a report | Yes | No | No | No |
| Approve a new or changed watch | Yes | No | No | No |
| Create, edit, pause or retire a watch | No | No | Yes | No |
| Manage roles | No | No | Yes | No |
| Label gold-set items in the labelling queue (text only, never `author_hash`) | No | No | No | Yes |
| Search, list or filter mentions by author | No | No | No | No |

Acceptance criteria:
- Every capability is enforced on the server by role, not only hidden in the interface.
- No tool, screen or export returns a username or handle ([ADR 0009](adr/0009-aggregate-only-reporting.md)).

#### FR-19 Keep an audit log

Every MCP call, model call and report version is logged with its `run_id`, along with watch changes, approvals, send-backs and drift holds.

Acceptance criteria:
- Given a `run_id`, the log lists every tool call, model call and draft version in that run.
- Given an approved report, the log shows who approved it and when.
- Log entries record ids and parameters; comment text stays in the stores.

#### FR-20 Alert editors to spikes (Phase 3)

Meltwater streaming delivers mentions to the ingest service by webhook, and a sharp rise in volume or change in sentiment for a watch raises an alert to editors.

Acceptance criteria:
- Alerts go to editors only, never to the client directly or to the public.
- An alert carries aggregate figures only, with no author data.
- Streamed mentions are used only for alerts; report figures come from daily collection (FR-5).
- Alert thresholds and the alert channel are defined in Phase 3.

## Report specification

Every report has the same sections in the same order, set by the watch's `report_template` (for example `weekly_briefing_v1`) and the client's style guide. The skeleton shows structure only: every `<...>` is a placeholder, and no figure or quote in this document is real.

```text
HEADER
  Watch: <watch id>          Period: <start date> to <end date> (MYT)
  Run: <run_id>              Snapshot: <snapshot_id>
  Status: <draft | approved> Approved: <editor role>, <date and time MYT>

1. HEADLINE VARIANTS (eight; the editor chooses or edits one)
  1. <headline stating the dominant sentiment>
  ...
  8. <headline stating the dominant sentiment>

2. SUMMARY
  <short paragraph: dominant sentiment, change from previous period, main drivers>

3. NET SENTIMENT
  Weighted:   <net sentiment>  (95% bootstrap range <low> to <high>)
  Unweighted: <unweighted net sentiment>
  Change from previous period: <change>
  Mentions analysed: <count>    Set aside by hygiene: <share>

4. ASPECTS
  Aspect     | Mentions | Net sentiment | Change   | Flag
  <aspect>   | <count>  | <net>         | <change> | <low volume>

5. SPLITS
  By platform:  <platform>  <mentions>  <net sentiment>  <change>
  By language:  <language>  <mentions>  <net sentiment>  <change>
  Client's own posts: <comment net sentiment>  <reaction breakdown: Like, Love, Haha, Angry, Sad>

6. DRIVERS AND SPIKES
  Driver: <what moved>, tied to <dated policy event or news> (<date>)
  Spike:  <date>, <volume or sentiment change>, tied to <event or "no matched event">
  New theme: <cluster name>, <share of mentions>

7. REPRESENTATIVE QUOTES
  "<quote as written>"  [<translation>]  <platform>, <language>, <aspect>

8. COVERAGE AND LIMITS
  Sources and volume per platform: <...>
  Language mix: <...>
  Share removed as likely bots: <share>
  Data gaps: <missing days and sources; coverage gaps confirmed with Meltwater>
  Changes this period: <watch config version, model version>
  Online comment is not the whole population and says nothing about voting intention.
```

Notice that coverage and limits is a numbered section like the others, not a footnote.

### Rules every report follows

- **Headlines.** The writer drafts eight variants in the client's house style. Each states the dominant sentiment; none uses an em dash.
- **Numbers.** Every figure comes from a named metric over the snapshot (FR-12). Net sentiment is the weighted mean below, always shown beside the unweighted figure:

  $$w_i = \left(1 + \ln(1 + \mathrm{likes}_i)\right) \cdot (1 - \mathrm{bot}_i)$$

  $$\text{Net sentiment} = \frac{\sum_i w_i s_i}{\sum_i w_i}, \qquad s_i \in [-1, +1]$$

  Here $s_i$ is the mention's sentiment score and $\mathrm{bot}_i$ its `bot_score`. The logarithm stops one viral comment from drowning out thousands of others.
- **Uncertainty.** Net sentiment carries a 95% bootstrap range. Any aspect with fewer than 200 mentions is marked low volume wherever it appears.
- **Drivers.** Each shift is tied to a dated policy event from the knowledge base or to news coverage in the snapshot, and may draw on stance and emotion labels. A spike with no matching event is reported as such; no cause is invented.
- **Quotes.** Representative quotes appear as written, with a translation where the original is not in the report's language. They carry no name, handle or identifying detail, and each resolves to a `mention_id` in the snapshot.
- **Scope of claims.** The report describes online comment in the sources covered. It does not speak for the whole population, and it says nothing about voting intention.

### Edge cases

| Situation | What the report does |
| --- | --- |
| First report for a watch | Change from the previous period shows "no previous period". |
| A source missing for a day | States the gap in coverage and limits; nothing is estimated. |
| Days when the watch was paused | States them as a data gap. |
| Aspect with fewer than 200 mentions | Marks it low volume in every table where it appears. |
| Watch config changed inside the period | States the change; marks the change from the previous period not comparable for affected aspects. |
| Classifier version changed between periods | States the change in coverage and limits. |
| Drift hold on the watch (FR-10) | No draft is produced; the editor is told. |
| Critic fails a third time | The draft reaches the editor with the critic's notes. |

## Non-functional requirements

Each requirement is a property PSI holds across every watch and every run. Figures are acceptance targets or planning figures, never results.

### NFR-1 Accuracy: the release gate

A new model, prompt or glossary replaces the current one only when it meets every target below on the 500-item held-out test set. The human ceiling is Krippendorff's alpha between the two independent annotators on the same items, per language; annotator agreement is the practical upper bound on classifier performance ([Mozetič et al. 2016](https://pmc.ncbi.nlm.nih.gov/articles/PMC4858191)).

| Check | Acceptance target |
| --- | --- |
| Sentiment (Krippendorff's alpha, per language) | At or above the human ceiling |
| Stance on the policy and on the government | At or above the annotators' alpha |
| Aspect detection | Macro-F1 of 0.80 or higher |
| Sarcasm | Recall of 0.70 or higher |
| Retrieval | Recall@10 of 0.85 or higher on 200 labelled queries |
| Quotes in a report | 100% found by `mention_id` (hard fail) |
| Numbers in a report | 100% match recomputation (hard fail) |
| Identifiable quotes | None (hard fail) |

- The gold set holds 1,500 Malaysian comments at launch, stratified by language and aspect: a 1,000-item few-shot pool and a 500-item held-out test set the model never sees. The test set is refreshed quarterly.
- A new classifier version first labels a seeded 10% of requests as shadow rows alongside the current version, and becomes the labelling version only after it passes the gate.
- Gemini on Vertex AI is the evaluated fallback, scored on the same gold set; a model change is a config change that must pass the same gate.

Details: [Evaluation plan](07-evaluation-plan.md).

### NFR-2 Timeliness

- The weekly draft is with the editor by 10:00 MYT on report day (Monday); the run opens at 07:00 MYT.
- Each day's batch job returns within its 24-hour window, so report day starts with the week already labelled.
- Final-day mentions still in a batch are labelled through the standard API, which adds at most US$0.34 a week at the planning volume.
- When the deadline is at risk, the orchestrator escalates to the editor; it does not skip a check.

### NFR-3 Traceability and reproducibility

- Every number in a report traces to a `snapshot_id`; recomputation matches 100% (hard fail).
- Prompts, label definitions and glossaries are versioned in git, and the version is stored on every row an agent writes.
- The classifier's model, prompt and settings are fixed per version, so re-running a snapshot gives the same labels in practice.
- Raw payloads are kept write-once, so normalisation can be replayed from them.

### NFR-4 Privacy: aggregate only

- PSI reports in aggregate only: no lists, profiles or look-ups of members of the public, and no feature answers "who said this".
- Authors are stored as salted hashes; `author_signals` serve bot scoring only.
- Tools return `author_hash` only, never usernames.
- Retrieval returns at most two results per `author_hash`, so one loud account cannot fill the evidence.
- Messages between agents carry references (`run_id`, `snapshot_id`, table version), never comment text.
- How Malaysia's PDPA applies to the vendor operating PSI is decided by counsel; counsel's sign-off is a go-live gate.

### NFR-5 Security

- People sign in with SSO and roles (FR-18); the editor console sits behind Identity-Aware Proxy.
- Agents hold no credentials. Each agent has its own service account, granted only its MCP servers; credentials such as the Meltwater token live in Secret Manager.
- Services use internal ingress only; Cloud SQL uses a private IP; VPC Service Controls wrap BigQuery, Cloud Storage and Vertex AI.
- Every agent card is signed and every agent connection uses mutual TLS; the orchestrator accepts only approved, signed cards.
- Comments are untrusted text: classifier output is schema-checked, and the writer never sees raw comments.
- PSI reads from platforms and never writes to them.

Details: [Security and threat model](11-security-and-threat-model.md).

### NFR-6 Data residency

- Every store runs in asia-southeast1 (Singapore), and the embedding model and reranker are self-hosted there.
- Running in Singapore is approved in writing by the client and JDN before go-live.
- Google's Malaysia region was still described as upcoming in November 2026 ([Google Malaysia blog](https://blog.google/intl/en-my/company-news/inside-google/google-investment-malaysia-digital-infrastructure-november-2026/)). PSI moves there when it opens, by redeploy and data copy.
- If in-country hosting is required earlier, the same design deploys to the AWS Asia Pacific (Malaysia) Region (ap-southeast-5), with Postgres replacing BigQuery ([AWS Malaysia region](https://aws.amazon.com/blogs/aws/now-open-aws-asia-pacific-malaysia-region)).
- Each model's availability in asia-southeast1 is confirmed at go-live; a model not offered there uses the global endpoint only with the client's written sign-off, and only for online calls. Batch labelling cannot use the global endpoint, so the classifier needs a gate-passing model offered in the region.

Details: [Deployment strategy](10-deployment-strategy.md), [ADR 0002](adr/0002-google-cloud-asia-southeast1-via-mygovcloud.md).

### NFR-7 Cost (planning figures)

Model-token cost per watch stays within the planning figures below. They use Anthropic list prices ([Claude pricing](https://platform.claude.com/docs/en/about-claude/pricing)) plus the 10% regional-endpoint premium, at RM 4.08 to the US dollar; they are planning figures, not measured values.

| Mentions a week (one watch) | Labelling a week | Report crew a week | Total a week | Total a month |
| --- | --- | --- | --- | --- |
| 25,000 | US$0.59 | US$3.89 | US$4.48 | US$19.41 (RM 79) |
| 100,000 (planning volume) | US$2.37 | US$3.89 | US$6.25 | US$27.10 (RM 111) |
| 400,000 | US$9.47 | US$3.89 | US$13.36 | US$57.87 (RM 236) |

- The report crew's cost does not grow with volume, because it reads metric outputs and retrieved comments, never the full week.
- Outside the token figures: the Meltwater licence (the same for a manual team) and Google Cloud infrastructure, a planning allowance of US$1,000 a month (about RM 4,080) for up to three watches, confirmed in the Google Cloud pricing calculator in Phase 0.
- With its own team of four (editor, platform engineer, two part-time annotators, RM 30,000 a month as a planning figure), one watch costs about RM 34,200 a month, excluding a small per-item cost for Chinese and Tamil annotation.
- Token spend is tracked per run, and the planning figures are recomputed from measured volumes after Phase 0 and Phase 1.

Details: [Token economics](09-token-economics.md).

### NFR-8 Recoverability

PSI is a scheduled report system, so its binding time target is the 10:00 MYT draft, not a continuous uptime figure.

- A failed run can be re-run from its snapshot and gives the same figures.
- Normalisation can be replayed from the write-once raw bucket.
- A failed daily batch job and a Meltwater outage each have a runbook; any data still missing on report day is stated as a gap.
- Every resource is defined in Terraform, with separate dev, staging and prod projects, so an environment can be rebuilt.

Details: [Report-day runbook](runbooks/report-day.md), [Batch job failure](runbooks/batch-job-failure.md), [Meltwater outage](runbooks/meltwater-outage.md), [Model rollback](runbooks/model-rollback.md).

### NFR-9 Auditability

- The audit log holds every MCP call, model call and report version with its `run_id` (FR-19).
- Every log line, tool call and model call is tagged with its `run_id` in Cloud Logging and Monitoring.
- The report store keeps every draft and every approved report with its snapshot id.
- Retention follows the Meltwater licence and each platform's terms; retention periods are set by counsel.

Details: [SLOs and observability](12-slos-and-observability.md).

### NFR-10 Licensed data

- PSI uses licensed and official data only: the Meltwater API and official platform APIs. It does not scrape.
- Storage and reuse of Meltwater and platform data follow their licence terms.

## Success measures

These are targets. PSI is not yet deployed, so none of them is a result.

| Measure | Target | Checked |
| --- | --- | --- |
| Release gate | Every acceptance target in NFR-1 met on the held-out set | Before a watch's first report, and before any model, prompt or glossary change ships |
| Weekly draft on time | Every weekly draft with the editor by 10:00 MYT on report day | Every report day |
| Hard-fail checks | No approved report with a number that fails recomputation, a quote not found by `mention_id`, or an identifiable quote | Every report |
| Editor send-backs and edits | Logged per watch; flat or falling over time; a rising trend triggers a prompt review | Weekly |
| Phase 2 exit | Four weekly reports in a row pass with minor edits only | Phase 2 gate |
| Labelling drift | No watch more than 0.05 below its gate score | Weekly drift check |
| Coverage statement | A coverage and limits box in every report | Every report |
| Token cost | Within the planning figures, recomputed from measured volumes | Monthly |

## Assumptions and dependencies

PSI cannot go live until the dependencies below are met; the planning assumptions are replaced by measured values as phases complete. Each is tracked in the [Risk register](risk-register.md).

| ID | Assumption or dependency | Needed by | If not met |
| --- | --- | --- | --- |
| D-1 | Meltwater API and MCP package procured. Today the client uses the Meltwater dashboard and file exports, not the API. The API is a paid add-on priced on export count, mention volume and daily analytics calls ([Meltwater API pricing basis](https://help.meltwater.com/en/articles/4723223-exporting-your-data-with-the-meltwater-api)); the MCP server needs an API package that includes it ([Meltwater MCP guide](https://developer.meltwater.com/guides/meltwater-mcp/overview)). | Phase 0 | No scheduled collection; tracked risk |
| D-2 | Meltwater's Malaysian coverage (Facebook, Instagram and TikTok comment text; Malay, Chinese and Tamil outlets) confirmed in writing | Phase 0 gate | Gaps stated in every coverage and limits box |
| D-3 | Singapore hosting approved in writing by the client and JDN | Phase 0 gate; before go-live | Deploy to the AWS Malaysia region with Postgres replacing BigQuery |
| D-4 | Counsel's sign-off on the PDPA, residency and retention periods | Phase 1 gate; go-live gate | No go-live |
| D-5 | Each Claude model available in asia-southeast1 | Go-live, per model | Global endpoint for online calls only, with the client's written sign-off; batch labelling needs a model offered in the region; otherwise the evaluated Gemini fallback, if it passes the gate |
| D-6 | Hosting bought through the MyGovCloud Cloud Framework Agreement, extended a third time in July 2026 ([JDN notice](https://mygovcloudcfa.jdn.gov.my/wp-content/uploads/2026/07/20260706_BPeD_Surat-Pemakluman_kpd_Agensi_Pelanjutan_CFA_Kali_Ke3.pdf)) | Phase 0 | Procurement route revisited ([ADR 0002](adr/0002-google-cloud-asia-southeast1-via-mygovcloud.md)) |
| D-7 | Access to the Meta Graph API, YouTube Data API, X owned reads and X API Enterprise under each platform's terms | Before each source is collected | Source missing; stated as a gap |
| D-8 | The client's media team tags its own posts for each watch | Each watch's activation | Owned-account split empty; stated in coverage and limits |
| A-1 | 100,000 mentions a week per watch (sensitivity: 25,000 and 400,000) | Replaced by Meltwater volumes in Phase 0 | Costs recomputed |
| A-2 | Pre-filter removes 20% of mentions before labelling | Measured in Phase 1 | Costs recomputed |
| A-3 | Infrastructure within US$1,000 a month for up to three watches | Confirmed in Phase 0 | Costs recomputed |
| A-4 | Two part-time annotators, contracted Chinese and Tamil annotators (two per language) and a senior adjudicator available to build the 1,500-item gold set | Phase 1 | No release gate, so no first report |

## Release plan

PSI is delivered in phases, each starting only when the gate before it passes: about 12 weeks from kickoff to three live watches. Durations are planning figures. The design and deployment plan is complete; development is in progress.

| Phase | Duration (planning) | Delivers | Gate to leave |
| --- | --- | --- | --- |
| Design and deployment plan | Not applicable | Product, design, architecture, evaluation, economics and deployment documents | Complete |
| 0 Access | About 2 weeks | Meltwater API and MCP package; coverage in writing; residency approval; legal review starts | Coverage gaps known; residency approved |
| 1 One watch | About 6 weeks | The `fuel_subsidy` watch end to end in one process behind the final A2A and MCP interfaces; gold set of 1,500; model bake-off (Claude and Gemini); reports hand-checked | All acceptance targets met; counsel signs off |
| 2 Full system | About 4 weeks | Agents split into A2A services; four MCP servers; critic and watch builder; three live watches | Four weekly reports in a row pass with minor edits only |
| 3 Scale | Ongoing | Monthly watches, spike alerts, editor drill-down | None |

Details: [Roadmap](roadmap.md).

## Related documents

- [README](../README.md)
- [System design](02-system-design.md)
- [Architecture](03-architecture.md)
- [Data model](04-data-model.md)
- [MCP tools](05-mcp-tools.md)
- [RAG and context](06-rag-and-context.md)
- [Evaluation plan](07-evaluation-plan.md)
- [Annotation guidelines](08-annotation-guidelines.md)
- [Token economics](09-token-economics.md)
- [Deployment strategy](10-deployment-strategy.md)
- [Security and threat model](11-security-and-threat-model.md)
- [SLOs and observability](12-slos-and-observability.md)
- [Agents](agents/README.md)
- [Roadmap](roadmap.md)
- [Risk register](risk-register.md)
- [Glossary](glossary.md)
- ADRs: [0001](adr/0001-licensed-and-official-data-only.md), [0002](adr/0002-google-cloud-asia-southeast1-via-mygovcloud.md), [0005](adr/0005-rag-never-counts.md), [0007](adr/0007-deterministic-orchestrator-and-hygiene.md), [0008](adr/0008-batch-labelling-50-per-request.md), [0009](adr/0009-aggregate-only-reporting.md)
- Runbooks: [Report day](runbooks/report-day.md), [Batch job failure](runbooks/batch-job-failure.md), [Meltwater outage](runbooks/meltwater-outage.md), [Model rollback](runbooks/model-rollback.md)

## Sources

- [Meltwater listening API overview](https://developer.meltwater.com/guides/listening/overview)
- [Meltwater API pricing basis](https://help.meltwater.com/en/articles/4723223-exporting-your-data-with-the-meltwater-api)
- [Meltwater MCP guide](https://developer.meltwater.com/guides/meltwater-mcp/overview)
- [Claude pricing](https://platform.claude.com/docs/en/about-claude/pricing)
- [Mozetič et al. 2016](https://pmc.ncbi.nlm.nih.gov/articles/PMC4858191)
- [CFA third extension (JDN)](https://mygovcloudcfa.jdn.gov.my/wp-content/uploads/2026/07/20260706_BPeD_Surat-Pemakluman_kpd_Agensi_Pelanjutan_CFA_Kali_Ke3.pdf)
- [Google Malaysia region upcoming](https://blog.google/intl/en-my/company-news/inside-google/google-investment-malaysia-digital-infrastructure-november-2026/)
- [AWS Malaysia region](https://aws.amazon.com/blogs/aws/now-open-aws-asia-pacific-malaysia-region)
