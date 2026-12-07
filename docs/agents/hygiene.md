# Hygiene agent

*Status: Development in progress · Not yet deployed · Deployment plan complete · Last updated: December 2026*

Hygiene sets noise aside before any model sees it: duplicates, likely bots and off-topic matches, found with rules and statistics and no LLM ([ADR 0007](../adr/0007-deterministic-orchestrator-and-hygiene.md)). Every mention gets a `bot_score` from 0 to 1, a capped sum of six named signals; at 0.8 or more the mention is set aside as `likely_bot`, and below that it counts in net sentiment with weight (1 − `bot_score`). Hygiene runs daily on new mentions and once over the whole period on report day, and every row it writes carries its `hygiene_version`, so a re-run reads exactly the scores the report used.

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

## Purpose

Hygiene decides which mentions the classifier labels and how much each one weighs, so it changes every headline figure ([FR-8](../01-prd.md#fr-8-set-aside-noise-before-any-model)). Its design goal is that every decision can be explained to the editor from the signals that fired, and that the same snapshot always gives the same scores.

| Item | Value |
| --- | --- |
| Service | `hygiene`, a Cloud Run service, deterministic Python, no Vertex AI role |
| Card | [`cards/hygiene.json`](cards/hygiene.json), served at `/.well-known/agent-card.json`, signed at deploy |
| Skills | `score_mentions` (daily and catch-up passes), `score_period` (period-wide pass on report day) |
| Called by | The orchestrator only: from `daily-cycle` after the daily cut, and from `report-run` before the seal |
| Writes | `psi.hygiene_flags`, only through `write_hygiene(batch)`, which no other service account may call |
| Planning assumption | The pre-filter removes 20% of mentions ([Token economics](../09-token-economics.md)) |
| Phase | Phase 1 in one process behind its final A2A skills; its own service from Phase 2 ([Roadmap](../roadmap.md)) |

What hygiene decides:

| Set-aside reason | Rule |
| --- | --- |
| `duplicate` | The same `author_hash` posts the same normalised text more than once (cross-posts, repeated comments); the earliest is kept |
| `off_topic` | A YouTube or X mention, not on a client post, that fails the watch's keywords and Boolean query re-applied in code; or a mention whose `lang` is outside the watch's `languages` |
| `likely_bot` | `bot_score` of 0.8 or more |

Set-aside mentions stay in the warehouse with their reason; they are never deleted and never labelled, and they feed `set_aside_share` in every coverage and limits box. A retained mention keeps its `bot_score`: net sentiment weights it by (1 − `bot_score`), and retrieval never returns one scoring 0.5 or more ([System design](../02-system-design.md#hygiene-pre-filter)). Spam has no reason code of its own: repeated promotional text is caught as `duplicate`, `copy_paste_wave` or the account signals.

Hygiene never names, lists or profiles an account, and no output says who ran a campaign. `burst_id` groups mentions, never accounts ([ADR 0009](../adr/0009-aggregate-only-reporting.md)).

## A2A skills

Both skills take references and return counts and versions; neither carries comment text. Tasks move through `working` to `completed` or `failed`, never `input-required`, and report completion by push notification ([Agents overview](README.md)).

The skill and the `run_id` decide the pass written to `hygiene_flags.pass`:

| Pass | Skill | When | `run_id` | Mentions scored | Rule set |
| --- | --- | --- | --- | --- | --- |
| `daily` | `score_mentions` | `daily-cycle`, after the daily cut (all sources landed, or 04:00 MYT), before embedding and labelling | Daily execution id `d-<watch_id>-<yyyymmdd>` | Loaded in the range, plus any earlier mention of the watch with no daily row of the current version | Current version |
| `catchup` | `score_mentions` | `report-run`, for mentions that landed after the last daily cut, before catch-up labelling | Report `run_id` `r-…` | Loaded in the range | The version pinned in the snapshot |
| `period` | `score_period` | `report-run`, after catch-up and before the seal | Report `run_id` | Every in-period mention in the snapshot's mention set | The version pinned in the snapshot |

When a candidate rule set is deployed beside the current one (see [Changing the rules](#changing-the-rules)), each pass also writes shadow rows under the candidate's version.

### `score_mentions`

The mention id range is the load window of one daily cut: mentions whose `loaded_at` falls after `loaded_after` and at or before `loaded_until`.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "urn:psi:hygiene:score_mentions:input:1",
  "type": "object",
  "additionalProperties": false,
  "required": ["run_id", "watch_id", "mention_range"],
  "properties": {
    "run_id": {"type": "string", "pattern": "^(d-[a-z][a-z0-9_]*-[0-9]{8}|r-[a-z][a-z0-9_]*-[wm][0-9]{8})$"},
    "watch_id": {"type": "string", "pattern": "^[a-z][a-z0-9_]*$"},
    "mention_range": {
      "type": "object", "additionalProperties": false,
      "required": ["loaded_after", "loaded_until"],
      "properties": {
        "loaded_after": {"type": "string", "format": "date-time"},
        "loaded_until": {"type": "string", "format": "date-time"}
      }
    }
  }
}
```

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "urn:psi:hygiene:score_mentions:output:1",
  "type": "object",
  "additionalProperties": false,
  "required": ["run_id", "watch_id", "pass", "hygiene_version", "selected", "scored",
               "set_aside", "flags", "bursts", "shadow", "table_version"],
  "$defs": {
    "reasons": {
      "type": "object", "additionalProperties": false,
      "required": ["duplicate", "likely_bot", "off_topic"],
      "properties": {
        "duplicate": {"type": "integer", "minimum": 0},
        "likely_bot": {"type": "integer", "minimum": 0},
        "off_topic": {"type": "integer", "minimum": 0}
      }
    },
    "flag_counts": {
      "type": "object", "additionalProperties": false,
      "required": ["new_account", "high_post_rate", "low_followers", "near_identical_text", "copy_paste_wave", "odd_hour_burst"],
      "properties": {
        "new_account": {"type": "integer"}, "high_post_rate": {"type": "integer"},
        "low_followers": {"type": "integer"}, "near_identical_text": {"type": "integer"},
        "copy_paste_wave": {"type": "integer"}, "odd_hour_burst": {"type": "integer"}
      }
    }
  },
  "properties": {
    "run_id": {"type": "string"},
    "watch_id": {"type": "string"},
    "pass": {"enum": ["daily", "catchup"]},
    "hygiene_version": {"type": "string", "pattern": "^hygiene-[0-9]+\\.[0-9]+\\.[0-9]+$"},
    "selected": {"type": "integer", "minimum": 0, "description": "Mentions selected for this pass"},
    "scored": {"type": "integer", "minimum": 0, "description": "Rows written now; equals selected less rows already written by an earlier attempt"},
    "set_aside": {"$ref": "#/$defs/reasons"},
    "flags": {"$ref": "#/$defs/flag_counts"},
    "bursts": {"type": "integer", "minimum": 0, "description": "Distinct burst_id values written"},
    "shadow": {
      "type": ["object", "null"], "additionalProperties": false,
      "required": ["hygiene_version", "scored"],
      "properties": {"hygiene_version": {"type": "string"}, "scored": {"type": "integer"}}
    },
    "table_version": {"type": "string", "format": "date-time", "description": "computed_at of the last row this task wrote"}
  }
}
```

### `score_period`

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "urn:psi:hygiene:score_period:input:1",
  "type": "object",
  "additionalProperties": false,
  "required": ["run_id", "snapshot_id"],
  "properties": {
    "run_id": {"type": "string", "pattern": "^r-[a-z][a-z0-9_]*-[wm][0-9]{8}$"},
    "snapshot_id": {"type": "string", "pattern": "^s-[a-z][a-z0-9_]*-[wm][0-9]{8}$"}
  }
}
```

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "urn:psi:hygiene:score_period:output:1",
  "type": "object",
  "additionalProperties": false,
  "required": ["run_id", "snapshot_id", "pass", "hygiene_version", "scored", "raised",
               "newly_set_aside", "campaign_flags", "bursts", "shadow", "table_version"],
  "properties": {
    "run_id": {"type": "string"},
    "snapshot_id": {"type": "string"},
    "pass": {"const": "period"},
    "hygiene_version": {"type": "string", "pattern": "^hygiene-[0-9]+\\.[0-9]+\\.[0-9]+$"},
    "scored": {"type": "integer", "minimum": 0},
    "raised": {"type": "integer", "minimum": 0, "description": "Mentions whose bot_score rose above their previous row"},
    "newly_set_aside": {
      "type": "object", "additionalProperties": false,
      "required": ["duplicate", "likely_bot"],
      "properties": {"duplicate": {"type": "integer"}, "likely_bot": {"type": "integer"}}
    },
    "campaign_flags": {
      "type": "object", "additionalProperties": false,
      "required": ["near_identical_text", "copy_paste_wave", "odd_hour_burst"],
      "properties": {
        "near_identical_text": {"type": "integer"}, "copy_paste_wave": {"type": "integer"},
        "odd_hour_burst": {"type": "integer"}
      }
    },
    "bursts": {"type": "integer", "minimum": 0},
    "shadow": {
      "type": ["object", "null"], "additionalProperties": false,
      "required": ["hygiene_version", "scored"],
      "properties": {"hygiene_version": {"type": "string"}, "scored": {"type": "integer"}}
    },
    "table_version": {"type": "string", "format": "date-time"}
  }
}
```

## MCP tools granted

Hygiene's service account holds five grants on two servers ([Architecture](../03-architecture.md#mcp-access-matrix)). It has no grant on `retrieval`, `reports` or Meltwater, and no Vertex AI role.

| Server | Tool | Access | Used for |
| --- | --- | --- | --- |
| `warehouse` | `query_mentions(watch, period, filters)` | Read | Mentions to score, with `text`, `parent_title`, `published_at`, `platform`, `source`, `kind`, `lang`, `is_owned`, `author_hash` and `author_signals` (hygiene is the only agent that receives `author_signals`); lookback windows; the newest hygiene row per mention of a named version (`latest_hygiene`), for the period pass; for a replay, each mention's label score in a sealed snapshot (`sentiment_score`). All through the `scoring` view ([MCP tools](../05-mcp-tools.md#query_mentions)) |
| `warehouse` | `get_snapshot(run_id)` | Read | Period, `ingest_hwm`, pinned `hygiene_version`, and whether the snapshot is already sealed |
| `warehouse` | `run_metric(name, params)` | Read | Replay baseline only: `set_aside_share` and `net_sentiment_weighted` of sealed snapshots |
| `warehouse` | `write_hygiene(batch)` | Write, sole owner | Rows into `psi.hygiene_flags` |
| `policy-kb` | `get_policy(watch)` | Read | The approved config in force: `languages`, `keywords`, `boolean_query`, `owned_posts` |

Every call carries the task's `run_id` in `_meta`. No tool accepts `author_hash` as an argument, so hygiene reads by watch and time, never by author ([MCP tools](../05-mcp-tools.md)).

## Model and settings

Hygiene uses no model ([ADR 0007](../adr/0007-deterministic-orchestrator-and-hygiene.md)). Its service account has no Vertex AI role, and the audit log should never show a model call attributed to it.

Its settings are a rule file in git. The file's git tag is the `hygiene_version` (format `hygiene-<major>.<minor>.<patch>`), stored on every row hygiene writes and pinned in each snapshot ([Data model](../04-data-model.md#hygiene_flags)). The values below are the starting values for `hygiene-1.0.0`; tuning moves them, and each change is a new version.

```yaml
hygiene_version: hygiene-1.0.0
normalise:                       # for comparison only; stored text is never changed
  unicode: NFKC
  lowercase: true
  remove: [urls, "@user", emoji, punctuation]
  collapse_repeated_letters_to: 2
  remove_parent_title: true      # a share that repeats its post's headline is not a copy
duplicate:
  key: [author_hash, normalised_text_sha256]
  daily_lookback_days: 7
  keep: earliest                 # by published_at, then mention_id
near_duplicate:
  tokens: {zh: cjk_character, default: whitespace_word}
  shingle_tokens: 3
  min_tokens: 8
  minhash_functions: 128
  lsh_bands: 32
  lsh_rows_per_band: 4
  verify_jaccard_at_least: 0.7
  seed: 7
signals:                         # contribution added to bot_score when the signal fires
  new_account:         {age_days_lt_7: 0.30, age_days_lt_30: 0.15}
  high_post_rate:      {posts_per_day_gte_50: 0.25, posts_per_day_gte_20: 0.10}
  low_followers:       {bucket_lt_100: 0.05}
  near_identical_text: {min_authors: 3, window_minutes: 10, add: 0.35}
  copy_paste_wave:     {min_authors: 10, window_hours: 24, add: 0.25}
  odd_hour_burst:      {hours_myt: "01:00-05:59", bin_minutes: 15, min_count: 20,
                        modified_z_above: 3.5, min_history_days: 14, add: 0.15,
                        counts_only_with_another_signal: true}
set_aside_precedence: [duplicate, off_topic, likely_bot]
```

Three values are fixed by the design, not by the rule file, and no version changes them: the `likely_bot` threshold of 0.8, the retrieval filter of `bot_score` below 0.5 (applied by the retrieval server), and the three set-aside reasons. A later version may override signal values per platform, as ADR 0007 expects tuning per platform and watch; `hygiene-1.0.0` uses one set.

## Context packet

Hygiene has no model and so no context packet. Each pass instead reads a fixed set of data through its tools.

| Pass | Mentions it writes rows for | Context it reads but does not rewrite |
| --- | --- | --- |
| `daily` | Selected mentions (see [A2A skills](#a2a-skills)) | Mentions published in the 7 days before the newest selected mention, for duplicates; the 24 hours before, for near-duplicate groups; per-bin counts for the trailing 28 days, for the odd-hour baseline; the approved config |
| `catchup` | Mentions loaded after the last daily cut | The same lookbacks; the approved config |
| `period` | Every in-period mention with `loaded_at` at or before the snapshot's `ingest_hwm` | The 24 hours before the period start, for groups that cross it; the trailing 28 days of per-bin counts; each mention's newest row of the pinned version |

## Procedure

Every pass runs the same nine steps over its input set; the passes differ only in what they select and how they combine with earlier rows. All steps are pure functions of the input rows, the rule file and the config, so one input always gives one output.

```mermaid
flowchart TD
    S["1. Select mentions and context"] --> N["2. Normalise text for comparison"]
    N --> O["3. Off-topic check"]
    O --> D["4. Exact duplicates by author"]
    D --> G["5. Near-duplicate groups: MinHash and LSH"]
    G --> B["6. Odd-hour bursts"]
    B --> SC["7. Score: capped sum of signals"]
    SC --> SA["8. Set-aside reason and burst_id"]
    SA --> W["9. Validate and write_hygiene"]
```

Notice that the off-topic and duplicate checks run before any scoring, but every mention still gets a `bot_score`, so the coverage box can report bot signals even among mentions set aside for another reason.

### 1. Select

- Read the selected mentions and the context windows in [Context packet](#context-packet) through `query_mentions`, and the config through `get_policy`.
- Sort everything by (`published_at`, `mention_id`) before any step, so results never depend on read order.
- Drop from the write set any mention that already has a row for (`hygiene_version`, `pass`, `run_id`). This makes a retry after a partial write add only the missing rows.
- The client's own posts (`kind = post` and `is_owned`) get a row with `bot_score` 0.000, no flags and no set-aside, so every mention carries a score; they are never labelled or counted as public reaction ([System design](../02-system-design.md#normalisation-and-dedupe)).

### 2. Normalise text for comparison

Normalisation exists only inside the pass, for steps 3 to 5; the stored `text` never changes. It applies NFKC, lower-cases, removes URLs, `@user`, emoji and punctuation, collapses runs of a repeated letter to two ("bagusss" becomes "baguss"), and removes any substring equal to the normalised `parent_title`, so a share that repeats its post's headline is not treated as a copy.

### 3. Off-topic check

- **Language.** A mention whose `lang` is not in the watch's `languages` is `off_topic`. `und` (undetermined, for example emoji only) is outside every watch's languages, so it is set aside here and shows in the set-aside share.
- **Query re-applied in code.** For mentions whose `source` is `youtube_api` or `x_api` and that are not `is_owned`, the evaluator applies the approved `boolean_query` to `parent_title` and `text` together, since a comment on a matching video inherits its topic. A mention that fails is `off_topic`. The evaluator implements only the grammar the [watch builder](watch-builder.md) is allowed to write: quoted phrases, single terms, a trailing `*` wildcard, AND, OR, NOT and parentheses.
- Meltwater already applied the query to its own export, and comments on the client's posts are on-topic by tag, so neither is re-checked. A mention that arrived from both Meltwater and the X API is one mention with a Meltwater version, so it is not re-checked either.

### 4. Exact duplicates

Within the watch, mentions with the same `author_hash` and the same SHA-256 of normalised text form a duplicate set. The earliest by (`published_at`, `mention_id`) is kept; the rest are `duplicate`. The daily pass compares against the 7-day lookback; the period pass compares across the whole period. Mentions with no `author_hash` (news) are never duplicates by this rule.

### 5. Near-duplicate groups

Near-identical text across different accounts is found with MinHash and locality-sensitive hashing (LSH), a conventional method for Jaccard similarity over large sets.

1. **Tokens.** Chinese (`zh`) text is split into single CJK characters; all other text into whitespace-separated words. Texts with fewer than 8 tokens after normalisation are left out, because short replies such as "Setuju!" (illustrative) are identical across many honest accounts.
2. **Shingles.** Each text becomes its set of 3-token shingles.
3. **Signatures.** 128 seeded 64-bit hash functions give a 128-value MinHash signature per text. The seed is in the rule file, so signatures are the same on every run.
4. **Candidates.** The signature is cut into 32 bands of 4 rows. Two texts sharing any band bucket become a candidate pair. With these settings a pair at Jaccard 0.7 becomes a candidate with probability above 0.999, while a pair at 0.3 does so about 23% of the time; every candidate is then checked exactly.
5. **Verify.** A candidate pair is kept only if the exact Jaccard similarity of the two shingle sets is 0.7 or more.
6. **Group.** Kept pairs are joined into groups by union-find, with the earliest member as the group's representative.

Within a group, two signals are tested per mention, counting distinct `author_hash` values (mentions with no author never count):

| Signal | Fires for a mention when |
| --- | --- |
| `near_identical_text` | At least 3 distinct authors in its group published within 10 minutes either side of it, its own author included |
| `copy_paste_wave` | Its group has at least 10 distinct authors within some 24-hour window that contains it |

The daily pass sees one day plus a 24-hour lookback, so a wave that crosses days is completed by the period pass.

### 6. Odd-hour bursts

Odd hours are 01:00 to 05:59 MYT. The watch's mentions are counted in 15-minute bins.

- A bin is a burst when it holds at least 20 mentions and its modified z-score against the same clock bin on each of the trailing 28 days is above 3.5: score = 0.6745 × (x − median) ÷ MAD. If MAD is zero, score = (x − median) ÷ (1.2533 × mean absolute deviation); if that is also zero, the count rule alone decides. This is the same rule as `spike_detection` ([System design](../02-system-design.md#named-metrics)).
- With fewer than 14 days of history, only the count rule applies.
- Every mention in a burst bin gets the `odd_hour_burst` flag. The flag adds to `bot_score` only when another signal also fired for that mention, because a policy announced late at night draws an honest late-night surge.

### 7. Score

Each signal that fires adds its contribution, and the sum is capped at 1:

$$\mathrm{bot\_score} = \min\left(1,\ \sum_{k} c_k\right)$$

| Signal code | Input | Fires when | Adds |
| --- | --- | --- | --- |
| `new_account` | `author_signals.account_age_days` | Under 7 days; or 7 to 29 days | 0.30; or 0.15 |
| `high_post_rate` | `author_signals.posts_per_day` | 50 or more; or 20 to 49.9 | 0.25; or 0.10 |
| `low_followers` | `author_signals.follower_bucket` | `lt_100` | 0.05 |
| `near_identical_text` | Near-duplicate group, times | Step 5 rule | 0.35 |
| `copy_paste_wave` | Near-duplicate group, times | Step 5 rule | 0.25 |
| `odd_hour_burst` | 15-minute bin counts | Step 6 rule, with another signal | 0.15 |

A NULL signal input never fires. A mention with no `author_hash` (news articles and their chunks) can fire none of the six, so it scores 0.000. The score is rounded to three decimal places.

The weights encode one rule of judgement: **account evidence alone, or coordination evidence alone, never sets a mention aside.** The three account signals add at most 0.60 and the three coordination signals at most 0.75, so reaching 0.8 needs both kinds. Below 0.8 a signal still lowers the mention's weight, and from 0.5 it leaves retrieval.

Worked example (illustrative accounts, illustrative text "Subsidi ni untuk siapa sebenarnya? Rakyat biasa tak rasa apa pun, semua naik harga"):

| Mention | Account signals | Group and time | Flags fired | `bot_score` | Outcome |
| --- | --- | --- | --- | --- | --- |
| A | 3 days old, 64 posts a day, `lt_100` | In a group of 12 authors within 6 minutes, 02:14 MYT in a burst bin | all six | min(1, 1.35) = 1.000 | Set aside, `likely_bot` |
| B | 4 years old, 2.1 posts a day, `1k_10k` | Same group, same bin | `near_identical_text`, `copy_paste_wave`, `odd_hour_burst` | 0.750 | Retained, weight × 0.25, not retrievable |
| C | 12 days old, 3 posts a day, `lt_100` | No group, 20:40 MYT | `new_account`, `low_followers` | 0.200 | Retained, weight × 0.8 |
| D | News chunk, no author | Not grouped | none | 0.000 | Retained, full weight |

Mention B shows the limit ADR 0007 names: an aged account taking part in a copy-paste wave is down-weighted, not removed, which is one reason every report shows the unweighted figure beside the weighted one ([R-04](../risk-register.md)).

### 8. Set-aside reason and `burst_id`

- **Reason.** If more than one reason applies, the first in the precedence `duplicate`, `off_topic`, `likely_bot` is recorded; `bot_score` and flags are stored whatever the reason. `set_aside` is true exactly when a reason is set.
- **`burst_id`.** A mention in a near-duplicate group that fired `near_identical_text` or `copy_paste_wave` takes the group's id. Otherwise a mention in an odd-hour burst bin takes the bin's id. The id is `b-` followed by the first 16 hex characters of the SHA-256 of `watch_id`, `hygiene_version` and the group's earliest `mention_id` (or the bin's start time), so a retry computes the same id. It names no campaign and no account.

### 9. Validate and write

Rows go through [Output validation](#output-validation), then to `write_hygiene(batch)` in batches of up to 1,000 rows. Each batch names the watch, `hygiene_version` and `pass`; each row carries `mention_id`, `published_at`, `bot_score`, `set_aside`, `set_aside_reason`, `flags` and `burst_id`; the server takes `run_id` from the call and sets `computed_at` at commit ([MCP tools](../05-mcp-tools.md#write_hygiene)) ([Data model](../04-data-model.md#hygiene_flags)). The task returns its artifact only after the last batch commits.

### The period pass

The period pass exists because coordinated bursts and copy-paste waves show only across days ([System design](../02-system-design.md#3-period-wide-hygiene-pass)). It runs after catch-up and before the seal, over the snapshot's mention set, under the snapshot's pinned `hygiene_version`.

1. Call `get_snapshot(run_id)`. If the snapshot is already sealed, write nothing and fail with `snapshot_sealed`: rows committed after `sealed_at` could never count, and a re-run of a sealed run skips this step ([Data model](../04-data-model.md#re-runs)).
2. Recompute duplicates across the whole period, and steps 5 and 6 across the period plus the 24 hours before it.
3. For each mention, combine with its newest row of the pinned version: the new `bot_score` is the larger of the earlier score and the recomputed one; flags are the union; `burst_id` is the period-wide one. A score therefore only rises in this pass.
4. Off-topic decisions are carried from the daily or catch-up row, because each was made against the config version in force that day. A mention with no earlier row is scored in full.
5. Write one `period` row per in-period mention. A mention whose score reaches 0.8 is set aside and leaves the figures, although its label is kept.

A monthly run makes the same pass over the calendar month.

### Changing the rules

A new `hygiene_version` moves net sentiment, so it is replayed over recent snapshots and reviewed before it becomes current ([ADR 0007](../adr/0007-deterministic-orchestrator-and-hygiene.md)). Because every snapshot pins one version, a version that is not yet current writes rows that no figure reads, the same isolation the classifier's shadow rows get.

```mermaid
stateDiagram-v2
    [*] --> Candidate: rule file tagged, tests pass
    Candidate --> Backfilled: first daily pass writes shadow rows
    Backfilled --> Reviewed: replay report reviewed
    Reviewed --> Current: reviewed release, outside report-day runs
    Reviewed --> [*]: rejected
    Current --> Retired: no unsealed run pins it
    Retired --> [*]
```

Notice that a candidate writes rows from its first day, but no snapshot reads them until a reviewed release makes it current.

1. **Candidate.** The new rule file is tagged and passes the tests in [Testing](#testing). It ships in the service image beside the current rule set; at most one candidate exists at a time.
2. **Backfill.** On its first daily pass, the candidate scores each active watch's open period, the trailing 28 days and the most recent sealed period, writing rows under its own version with `pass = daily` and the day's daily execution id. From then on every pass writes candidate rows beside current ones. When it becomes current, every day the next snapshot reads already has rows of the new version.
3. **Replay.** For each active watch, hygiene recomputes the last four sealed weekly snapshots (or the last sealed monthly one) under the candidate, over each snapshot's own mention set, including the period-pass logic. The replay report gives, per snapshot, the set-aside share per reason and weighted net sentiment under the candidate beside the approved figures from `run_metric`, and the number of mentions whose `bot_score` moved by 0.1 or more. The candidate figures are computed in code with the same formula as `net_sentiment_weighted`, from the pinned label scores; they are review evidence and never enter a findings pack. The report holds counts and figures only and goes to the change record.
4. **Review.** The platform engineer and the editor review the report. Every shift in set-aside share or net sentiment must be explained by the rule change, and the candidate must not lower `likely_bot` precision on the labelled sample.
5. **Promote.** A reviewed release makes the candidate current. It is never applied between 07:00 MYT and the seal of a report run that day, so a run's pinned version is always available. The next freeze pins the new version, and the coverage and limits box of the first report under it can state the change, because the snapshot records both versions' ids across the comparison.
6. **Retire.** The previous rule set stays in the image until no unsealed run pins it.

## Prompt outline

None. Hygiene has no prompt. The rule file plays the part a prompt plays for the LLM agents: it is versioned in git, reviewed as a change, tested against fixtures and labelled samples, and its version is stored on every row.

## Output validation

Code validates every row and the artifact before anything is written or returned. A violation fails the task without writing the offending batch; it indicates a code fault, not bad data, so it alerts the platform engineer.

| Check | Rule |
| --- | --- |
| One row per selected mention | Rows written plus rows already present equal `selected`; no `mention_id` twice per (`hygiene_version`, `pass`, `run_id`) |
| Score range | `bot_score` in [0, 1] with three decimal places, and equal to the capped sum of the contributions of the flags that fired |
| Reason consistency | `set_aside` is true exactly when `set_aside_reason` is set; `likely_bot` only with `bot_score` of 0.8 or more; the precedence holds |
| Enumerations | `pass` in `daily`, `catchup`, `period`; reasons in `duplicate`, `likely_bot`, `off_topic`; flags only from the six signal codes |
| `burst_id` | Present only with `near_identical_text`, `copy_paste_wave` or `odd_hour_burst`; matches `^b-[0-9a-f]{16}$` |
| Period pass monotonic | No `period` row has a lower `bot_score` than the mention's previous row of the same version |
| Version | Every row's `hygiene_version` is the current version (daily) or the snapshot's pinned version (catch-up and period), or the candidate for shadow rows |
| Client posts | `kind = post` with `is_owned` has `bot_score` 0.000 and no set-aside |
| No identity | No row, artifact field or log line holds `author_hash`, `author_signals` or text |
| Artifact | Valid against the skill's output schema; counts equal the rows written |

## Failure modes

| Failure | Detection | Behaviour |
| --- | --- | --- |
| `warehouse` or `policy-kb` server unavailable | Tool errors after backoff | Two agent-level retries, then the task fails and the orchestrator retries once. Embedding and labelling wait, because no model may see unscored mentions. Mentions left unscored are picked up by the next daily pass. |
| Crash mid-write | Task restarts with rows already present | Selection skips written rows; determinism gives the same values for the rest; nothing is written twice |
| Snapshot already sealed at `score_period` | `get_snapshot` | Write nothing, fail with `snapshot_sealed`; the orchestrator treats the step as done in a re-run |
| Pinned version not in the image | Version check at task start | Fail with `hygiene_version_unavailable`; the platform engineer is alerted; the run cannot seal, so the 09:30 MYT at-risk notice reaches the editor if it is not fixed |
| Approved `boolean_query` fails to parse | Evaluator error | Fail with `config_invalid` and alert; the pass never guesses which mentions are on topic. The watch builder and console validate the query at approval, so this is a fault, not an expected state. |
| A platform stops supplying `author_signals` | NULL rate alarm (see [Observability](#observability)) | Account signals stop firing for that platform; scores fall silently unless the alarm is acted on; the platform engineer checks the collector and the vendor |
| Volume at the 400,000-a-week sensitivity case | Selected counts | Memory is sized so a weekly period pass fits in one task at that volume. Beyond it, the period pass groups by language, since near-duplicate text rarely crosses languages, and records that it did. |
| Organic copying (a shared petition text, a slogan, a headline) | Groups of honest accounts | Headline text is removed before comparison; short texts are not grouped; coordination evidence alone tops out at 0.75, so such mentions are down-weighted, not removed |
| Honest late-night surge after an announcement | Odd-hour burst bins | The flag is recorded, but adds to the score only with another signal |
| Adversary tuned to the rules | Aged accounts, varied text | Passes the signals: a stated limit of rules ([R-04](../risk-register.md)). Every report shows the unweighted figure and the share removed as bots; the analyst ties spikes only to policy events. |

## Observability

Every log line and tool call carries the task's `run_id`; logs carry counts, ids and versions only, never text or `author_hash` ([SLOs and observability](../12-slos-and-observability.md)).

| Signal | Granularity | Use |
| --- | --- | --- |
| Share set aside, per reason | Per watch, per day, per pass | The main health signal; the same shares feed `set_aside_share` in reports |
| Flag rate per signal code | Per watch, per platform, per day | Shows which rule drives a change |
| `bot_score` histogram (ten bins of 0.1) | Per watch, per day | Shifts in the down-weighted middle band, which the set-aside share does not show |
| Bursts and group sizes | Per watch, per day | Size of coordinated activity, as counts of mentions |
| `author_signals` NULL rate | Per platform, per day | Detects a source that stopped supplying account fields |
| Rows written against selected | Per task | Must be equal |
| Pass duration | Per task | Against the step timeout in `daily-cycle` and `report-run` |
| Shadow statistics | Per candidate version | The same shares and histogram for the candidate, for review |

Drift alarms, all to the platform engineer:

- **Set-aside shift.** The share set aside for a reason on a day has a modified z-score above 3.5 against the trailing 28 days (the `spike_detection` rule). This is R-04's early-warning signal ([Risk register](../risk-register.md)).
- **Bots week on week.** The weekly `likely_bot` share jumps against the previous week by more than the daily alarm would show; the editor sees the same share in the coverage box.
- **Signals missing.** A platform's `author_signals` NULL rate moves by the same z-score rule.
- **Off-topic after a config change.** The off-topic share rises in the two weeks after a new config version, a signal for R-06 that the query changed coverage.
- **Model calls.** Any model call attributed to hygiene in the audit log is an incident ([ADR 0007](../adr/0007-deterministic-orchestrator-and-hygiene.md)).

## Security and privacy

- **`author_hash` stays in memory.** Hygiene uses it only to count distinct authors and to find one author's exact repeats inside a pass. `psi.hygiene_flags` has no author column; no artifact or log holds a hash ([Data model](../04-data-model.md#where-author_hash-lives)).
- **No look-ups by author.** Hygiene reads by watch and time; no tool takes `author_hash`; `posts_per_day` comes from the coarse `author_signals` computed at ingest, never from reading an account's other posts.
- **Coarse signals only.** Account age in days, a follower bucket and a posting rate. Hygiene is the only agent that receives them, and only for scoring ([Data model](../04-data-model.md#what-author_signals-contain)).
- **No attribution.** `burst_id` groups mentions; reports state shares and counts of coordinated activity and never claim who ran a campaign.
- **No model, no injection path.** Comment text is hashed, shingled and compared, never interpreted, so an instruction inside a comment has nothing to act on ([R-20](../risk-register.md)).
- **Least privilege.** Grants on `warehouse` (four tools) and `policy-kb` (`get_policy`) only; no Vertex AI role; no credentials.
- **Published values are starting values.** This repository shows the design and its starting values; the rule file tuned in Phase 1 will live in the private codebase, so the thresholds an adversary would aim under are not published.

## Testing

| Test | Environment | What it proves |
| --- | --- | --- |
| Rule unit tests | dev | Each signal at its boundaries (6 and 7 days, 29 and 30 days, 19.9 and 20 posts a day, 49.9 and 50, two and three authors, the 10-minute edge, the MAD-zero path, fewer than 14 days of history), each with hand-computed expected scores |
| Property tests | dev | Shuffled input gives identical rows; a second run writes nothing; account signals alone never exceed 0.60 and coordination signals alone never exceed 0.75; no-author mentions score 0.000; the period pass never lowers a score |
| Near-duplicate tests | dev | Pairs of known Jaccard similarity are grouped or not as the 0.7 rule says; texts under 8 tokens and headline repeats are never grouped; Chinese text groups by characters |
| Query evaluator tests | dev | The same query fixtures the watch builder's validator uses parse identically; field operators fail |
| Recorded-fixture passes | dev | Daily, catch-up and period passes over recorded fixture days, with invented text and fake hashes, equal golden outputs row for row. Synthetic campaigns are injected into fixture days (a copy-paste wave from new accounts, an aged-account wave, an honest late-night surge) and give the expected flags and outcomes. |
| Labelled bot and organic samples | staging | Groups and mentions labelled independently by two reviewers (the platform engineer and the senior adjudicator) from what hygiene sees, with each `author_hash` replaced by a per-sample letter. Hard organic cases are included: shared headlines, petition text, short agreement replies, an announcement surge. Precision and recall of `likely_bot` and of each coordination flag are recorded per version; a candidate may not lower `likely_bot` precision. |
| Replay | staging on the replay set, then prod before promotion | In staging, the release gate's hygiene replay on copied snapshots ([Evaluation plan](../07-evaluation-plan.md#what-triggers-the-gate)); in prod, the replay over live sealed snapshots in [Changing the rules](#changing-the-rules), because only prod holds the current weeks and the candidate's shadow rows |
| Privacy scan | dev and staging | No row, artifact or log line contains `author_hash`, `author_signals` or comment text |

## Related documents

- [Agents overview](README.md) and the other agent specs: [orchestrator](orchestrator.md), [watch builder](watch-builder.md), [classifier](classifier.md), [analyst](analyst.md), [writer](writer.md), [critic](critic.md)
- [Hygiene card](cards/hygiene.json)
- [PRD](../01-prd.md): FR-8, FR-6 and NFR-3
- [System design](../02-system-design.md): the hygiene pre-filter, the period-wide pass and the named metrics
- [Architecture](../03-architecture.md): the MCP access matrix and the daily sequence
- [Data model](../04-data-model.md): `psi.hygiene_flags`, `psi.mentions_as_of`, `author_signals`
- [MCP tools](../05-mcp-tools.md), [Token economics](../09-token-economics.md), [Security and threat model](../11-security-and-threat-model.md), [SLOs and observability](../12-slos-and-observability.md)
- [ADR 0007](../adr/0007-deterministic-orchestrator-and-hygiene.md), [ADR 0009](../adr/0009-aggregate-only-reporting.md), [ADR 0005](../adr/0005-rag-never-counts.md)
- [Risk register](../risk-register.md): R-04, R-06, R-20; [Report-day runbook](../runbooks/report-day.md); [Glossary](../glossary.md)
