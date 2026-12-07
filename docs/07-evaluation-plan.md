# Evaluation plan

*Status: Development in progress · Not yet deployed · Deployment plan complete · Last updated: December 2026*

The bar PSI's classifier must clear is the human ceiling: per language, its sentiment agreement with adjudicated labels must be at or above the agreement between two trained annotators labelling the same comments. No model, prompt, glossary, embedding model or reranker reaches the prod project until it passes the release gate on a 500-item held-out test set that the model never sees as an example. Every accuracy figure in this document is an acceptance target, not a result; PSI is not yet deployed and nothing here has been measured.

## Contents

- [Why the human ceiling is the bar](#why-the-human-ceiling-is-the-bar)
- [The evaluation cycle at a glance](#the-evaluation-cycle-at-a-glance)
- [Gold set](#gold-set)
- [Metric definitions](#metric-definitions)
- [Confidence intervals and the decision rule](#confidence-intervals-and-the-decision-rule)
- [The release gate](#the-release-gate)
- [Phase 1 model bake-off](#phase-1-model-bake-off)
- [Monitoring once a watch is running](#monitoring-once-a-watch-is-running)
- [Languages that fail the gate](#languages-that-fail-the-gate)
- [Evaluation artefacts and where they live](#evaluation-artefacts-and-where-they-live)
- [Related documents](#related-documents)
- [Sources](#sources)

## Why the human ceiling is the bar

Sentiment has no ground truth beyond what careful people agree on, so PSI measures its classifier against people and sets the bar where people stop agreeing with each other.

The basis is Mozetič et al. 2016, a study of 1.6 million human-labelled tweets in 13 European languages ([Mozetič et al.][mozetic]):

| Finding | What PSI takes from it |
| --- | --- |
| Annotator agreement is the practical upper bound on classifier performance, and classifiers approach it with enough training data | The target for sentiment is the agreement of PSI's own two annotators, measured per language on the same held-out items. Asking for more than humans achieve would be asking the model to match noise. |
| Agreement varies widely by language; English inter-annotator alpha was 0.613 | One ceiling for all languages would be too high for some and too low for others. Each language (Malay, English and Manglish, Chinese, Tamil) gets its own. |
| Rule of thumb: alpha above 0.4 between annotators, above 0.6 for an annotator's agreement with themselves | A language whose inter-annotator alpha is 0.4 or below has no usable ceiling: its guidelines are revised and its items relabelled before it can gate anything ([R-16](risk-register.md#model-quality)). Every annotator also passes a self-agreement check above 0.6 (see [Annotation protocol](#annotation-protocol)). |
| About 20,000 high-quality annotations already give reasonable performance | PSI's 1,500 launch items are far fewer than that, so PSI does not train its own classifier. It prompts a general model with the 30 nearest labelled examples per request and holds it to the same human bar. The gold set's job is coverage of slang, aspects and sarcasm, and an honest test, not training volume. |

Mozetič et al. measure agreement with Krippendorff's alpha on the ordered classes negative, neutral and positive, using the interval form of the coefficient. PSI uses the same form for sentiment, so its ceilings read on the same scale as the 0.613 and the 0.4 rule of thumb ([Krippendorff's alpha](#krippendorffs-alpha)).

## The evaluation cycle at a glance

Evaluation runs at four points: before a change ships (release gate), while it is trialled on real traffic (canary), every week once a watch is running (drift check and alarms), and every quarter (test-set refresh). The gold set feeds all four, and corrections flow back into it.

```mermaid
flowchart LR
    CH["Proposed change"] --> TR{"Gate trigger?"}
    TR -- "no" --> FX["Fixture tests only"]
    TR -- "yes" --> FZ["Freeze inputs in staging"]
    FZ --> RUN["Score held-out set, queries, replays"]
    RUN --> CMP{"Every target met?"}
    CMP -- "no" --> REJ["Rejected; gate record kept"]
    CMP -- "yes" --> SIGN["Gate record signed"]
    SIGN --> CAN["Canary: 10% shadow rows in prod"]
    CAN --> PRO["Promote"]
    PRO --> BL["Back-label open period and trailing 28 days"]
    BL --> PIN["Snapshots pin the new version"]
    PIN --> DR["Weekly drift check"]
    DR -- "more than 0.05 below reference" --> HOLD["Drift hold on the watch"]
    HOLD --> CH
```

Notice that a failed gate leaves a record too, and that a drift hold can only end by sending a change back through the same gate.

## Gold set

The gold set is the human-labelled reference for every label target: 1,500 Malaysian comments at launch, split once and for ever into a 1,000-item few-shot pool and a 500-item held-out test set. It lives in the Postgres `gold` schema ([Data model](04-data-model.md#goldgold_items-and-goldgold_labels)).

### Composition at launch

The launch set is drawn from the `fuel_subsidy` watch, the Phase 1 watch. Each item is one retained mention (not set aside by hygiene, never the client's own post) with its parent post headline, which annotators see exactly as the classifier does.

| Stratum (`stratum`) | Languages | Annotators | Held-out | Pool | Total |
| --- | --- | --- | --- | --- | --- |
| `ms` | Malay | The two part-time annotators | 125 | 250 | 375 |
| `en_manglish` | English and Manglish (`lang` = `en`) | The two part-time annotators | 125 | 250 | 375 |
| `zh` | Chinese | Two contracted native-speaker annotators, paid per item | 125 | 250 | 375 |
| `ta` | Tamil | Two contracted native-speaker annotators, paid per item | 125 | 250 | 375 |
| **Total** | | | **500** | **1,000** | **1,500** |

Why equal allocation rather than allocation by volume:

- **Held-out.** Sentiment is gated per language, so each language's alpha needs the same precision. Allocating by volume would leave Chinese and Tamil with too few items to tell a pass from a fail.
- **Pool.** Requests are grouped by language, so the 30 nearest examples for a Tamil request come mostly from Tamil items. Chinese and Tamil are the languages most at risk of missing the ceiling ([R-15](risk-register.md#model-quality)); starving their pool would make that risk worse. The weekly additions then follow where the classifier is least confident, which tilts growth toward the weaker languages without a rule.

A code-switched comment belongs to the stratum of its dominant language; Manglish is `en`. An annotator who finds an item in the wrong stratum flags it, and it is withdrawn and replaced before anyone labels it.

### Balancing aspects and rare labels

Aspects are known only after labelling, so each stratum fills in two stages.

1. **Random draw.** Items are drawn at random within the stratum from the watch's retained mentions, spread across the collection weeks and across platforms in proportion to their volume, with every platform present.
2. **Top-up.** After adjudication, the counts are checked against the quotas below. For each shortfall, more candidates are drawn at random from mentions that match the aspect's cue words in the [Annotation guidelines](08-annotation-guidelines.md), and labelled under the full protocol. A top-up item that turns out not to name the aspect stays in the set; it is still a valid item. Model predictions are never used to choose held-out items, because that would favour items the model already gets right.

| Quota (per stratum) | Held-out (125) | Pool (250) |
| --- | --- | --- |
| Items naming each of the watch's aspects (`price`, `allowance`, `eligibility`, `access`, `leakage`, `fiscal_savings`) | At least 15 per aspect | At least 25 per aspect |
| Items naming no aspect | At least 20 | No quota |
| Items adjudicated sarcastic | At least 15 | No quota |
| Items with a stance other than `none`, per target (`stance_policy`, `stance_govt`) | Checked before each gate: at least 30 across the gate languages, or topped up | No quota |

A mention can name several aspects, so one item can count toward several quotas. Because of the top-up, the held-out set over-represents rare aspects and sarcasm compared with live traffic. That is deliberate: the gate measures whether the classifier can recognise each class, while the weekly drift check, drawn at random, measures it on the live mix.

### Annotation protocol

Every item, in every split, gets two independent labels and an adjudicated label. Field values and their definitions are in the [Annotation guidelines](08-annotation-guidelines.md).

| Step | Rule |
| --- | --- |
| Assign | Malay and English/Manglish items go to the two part-time annotators. Chinese and Tamil items go to the two contracted native-speaker annotators for that language, who use the same tool, guidelines and form. |
| Label independently | Each annotator labels every field: sentiment label, aspects (each with its own sentiment label), `stance_policy`, `stance_govt`, emotion and sarcasm. The tool shows neither the other annotator's row nor any model label until both rows exist. |
| Freeze | Once both rows exist, the `annotator_1` and `annotator_2` rows are immutable. Agreement, and so the human ceiling, is always computed on these first-submitted rows, before adjudication. |
| Adjudicate | Where the two agree on every field, the adjudicated row is copied (`auto_agreed`). Otherwise the senior adjudicator settles each disagreeing field. For Chinese and Tamil, each annotator attaches a one-line English rationale to every field they label, and the adjudicator decides from the text, both rationales and the guidelines. No item enters either split without an adjudicated row. |
| Record | Every row stores `guideline_version`. A guideline change that alters a definition triggers relabelling of the affected items before the next ceiling is computed. |

**Self-agreement.** Each annotator relabels 30 of their own items, chosen at random and shown blind, at least two weeks after first labelling them. Their sentiment alpha against their own earlier labels must be above 0.6, Mozetič et al.'s rule of thumb. An annotator below it is retrained on the guidelines, and their unadjudicated items return to the queue. Self-agreement labels are stored for this check only and never become gold labels.

**Order of work.** The 500 held-out items are labelled first, because the release gate cannot run without them; the 1,000-item pool fills behind them ([R-02](risk-register.md#delivery)).

### Splits and isolation

The held-out set is never shown to the model as an example, never used to develop a prompt, and never moves to the pool.

| Rule | How it is enforced |
| --- | --- |
| Split set once | `gold.gold_items.split` is set at insert; a trigger rejects any update of it. A retired held-out item is never moved to the pool. |
| Held-out never an example | `vectors.gold_examples`, the only table the classifier's few-shot search reads, has `CHECK (split = 'pool')` and a composite foreign key to `(gold_item_id, split)`, so a held-out item cannot be inserted ([Data model](04-data-model.md#vectorsgold_examples)). `search_examples` reads only that table. |
| Corrections never held-out | `CHECK (origin <> 'editor_correction' OR split = 'pool')`. Low-confidence items also join the pool only: both are chosen because they are hard, so they would skew a test set. |
| No near-duplicates across splits | Before an item enters either split, it is compared with the other split by normalised text and by hygiene's near-identical-text rule. A match is rejected, so a copy-paste wave cannot leak an answer into the examples. |
| No error-hunting on held-out items | Prompt development uses pool items only. When a pool item is scored during development, `search_examples` excludes the item itself. Gate records hold aggregate scores and confusion matrices; per-item held-out outputs are readable only by the gate job's service account and the senior adjudicator. |

Held-out items do reach the model in one way: as items to label in a gate run, exactly as live mentions are labelled. That is what "never shown to the model" means here: never as an example, never in a prompt, never as feedback.

### Growth, new watches and the quarterly refresh

The gold set grows every week and the test set turns over every quarter, so the bar keeps pace with new slang and new topics.

| Source | Volume | Split | Labelling |
| --- | --- | --- | --- |
| Editor corrections and low-confidence items | About 100 new labels a week | Pool only | Full protocol; the item joins the few-shot pool after adjudication and is eligible from the next daily batch |
| New watch | 300 comments before the watch's first live report | 150 pool, 150 held-out | Full protocol; same quotas per aspect, applied to the watch's 150 held-out items as a whole; held-out spread across the watch's languages as evenly as possible (38, 38, 37, 37 for four languages, the extra items going to `ms` then `en_manglish`) |
| Quarterly refresh | 25% of each watch's held-out items in each stratum, oldest first | Held-out | Retired items get `retired_at` and stay retired. Replacements are drawn at random from the past quarter's retained mentions of the same watch and stratum, under the same quotas, and labelled under the full protocol. |

Each refresh, and each new watch's held-out items, starts a new **held-out version**: a freeze time at which the active items (adjudicated, added before it, not retired by it) are fixed. Human ceilings are recomputed on every new held-out version, and the current classifier version is re-scored on it straight away (see [Languages that fail the gate](#languages-that-fail-the-gate)). The editor's corrections never enter the held-out set, by construction.

Low-confidence items are mentions whose model-reported `confidence` falls below the classifier's low-confidence threshold ([Classifier agent](agents/classifier.md)). Editor corrections take priority in the weekly queue; low-confidence items fill the rest, spread across languages.

## Metric definitions

Every target is computed by code over adjudicated labels, model outputs and retrieval results, with no judgement in the arithmetic. This section fixes each formula exactly, so two people running the gate get the same number.

### Krippendorff's alpha

Krippendorff's alpha is one minus the ratio of observed to expected disagreement:

$$\alpha = 1 - \frac{D_o}{D_e}, \qquad D_o = \frac{1}{n}\sum_{c}\sum_{k} o_{ck}\,\delta^2_{ck}, \qquad D_e = \frac{1}{n(n-1)}\sum_{c}\sum_{k} n_c\, n_k\, \delta^2_{ck}$$

Here $o_{ck}$ is the coincidence matrix (how often value $c$ is paired with value $k$ on the same item, counting both orders), $n_c = \sum_k o_{ck}$, and $n$ is the number of pairable values. Every alpha in PSI compares exactly two coders per item, either two annotators or the model against the adjudicated label, and every item in a gate run has both values, so no item is dropped.

| Field | Values compared | Level of measurement | Difference function $\delta^2_{ck}$ |
| --- | --- | --- | --- |
| Sentiment | Label mapped to negative = −1, neutral = 0, positive = +1 | Interval | $(c - k)^2$ |
| `stance_policy`, `stance_govt` (each separately) | `support`, `oppose`, `mixed`, `none` | Nominal | 0 if equal, else 1 |
| Emotion | `anger`, `worry`, `relief`, `approval`, `mockery`, `none` | Nominal | 0 if equal, else 1 |
| Each aspect, as present or absent (diagnostic) | 1 or 0 | Nominal | 0 if equal, else 1 |

**Why interval for sentiment, not ordinal.**

1. **Like for like with the basis.** Mozetič et al. report interval alpha on the same three ordered classes, so PSI's ceilings, the 0.613 and the 0.4 rule of thumb are on one scale.
2. **It matches how labels are used.** Net sentiment is a mean of scores, an interval quantity. Under the interval form, confusing negative with positive costs four times as much as a one-step slip, which mirrors the damage each does to a mean.
3. **Comparable across languages.** Krippendorff's ordinal form sizes each step by how many values fall in the categories, so its distances would shift with each language's label mix. The interval form keeps one fixed distance for every language.

The model's sentiment is compared as a **label**, derived in code from its score (below −0.2 negative, above +0.2 positive, otherwise neutral), because annotators label three classes, not a score. Nominal sentiment alpha is reported beside the interval figure as a diagnostic.

**Multi-label aspects** are not scored with alpha in the gate. A set of aspects per item has no single value to compare, so aspects are scored per aspect as binary decisions and averaged by macro-F1 (below). Per-aspect sentiment is a diagnostic.

### Human ceiling

The human ceiling for a stratum is the sentiment alpha between the `annotator_1` and `annotator_2` rows of that stratum's active held-out items, before adjudication. The model's sentiment alpha for the stratum is computed between its derived labels and the `adjudicated` rows of the same items. Both are computed on the same item set in every bootstrap resample, so the comparison is paired.

The ceiling is usable only if it is above 0.4 (Mozetič et al.'s rule of thumb). A stratum at or below 0.4 cannot gate: its sentiment is withheld until its guidelines are revised and its items relabelled ([R-16](risk-register.md#model-quality)).

Comparing model-against-adjudicated with annotator-against-annotator is the target as specified, and it is a slightly easier comparison for the model, because an adjudicated label is cleaner than either annotator's. The gate record therefore also reports the model's alpha against each single annotator, and the drift check uses that like-for-like figure as its reference ([Weekly drift check](#weekly-drift-check)).

### Stance alpha

For each target separately, `stance_policy` and `stance_govt`, the model's nominal alpha against the adjudicated rows must be at or above the annotators' nominal alpha on the same items. Stance is pooled across the gate languages (the languages that met their sentiment target in this run), because stance is reported only for those languages, and because about 125 items per language, most of them `none`, are too few to compare per language. Per-language stance alpha is reported as a diagnostic. The two targets are never combined.

### Aspect macro-F1

Aspect detection is scored per watch, on that watch's held-out items in every language, because aspect counts are reported for every language, including any whose sentiment is withheld.

For watch $W$ with aspect list $A_W$ and held-out items $H_W$, each aspect $a$ is a binary decision per item:

$$\mathrm{TP}_a = \#\{\text{model and adjudicated both name } a\}, \quad \mathrm{FP}_a = \#\{\text{model names } a,\ \text{adjudicated does not}\}, \quad \mathrm{FN}_a = \#\{\text{adjudicated names } a,\ \text{model does not}\}$$

$$F1_a = \frac{2\,\mathrm{TP}_a}{2\,\mathrm{TP}_a + \mathrm{FP}_a + \mathrm{FN}_a}, \qquad \text{macro-F1}_W = \frac{1}{|A_W|}\sum_{a \in A_W} F1_a$$

The aspect's own sentiment does not enter this score. The quotas guarantee every aspect has positives, so no $F1_a$ is undefined. A candidate must reach a macro-F1 of 0.80 or higher on every active watch.

### Sarcasm recall

Sarcasm recall is the share of items adjudicated sarcastic that the model also flags, pooled across the gate languages:

$$\text{recall} = \frac{\#\{\text{model } x = 1 \text{ and adjudicated sarcastic}\}}{\#\{\text{adjudicated sarcastic}\}}$$

The target is 0.70 or higher. Precision is reported beside it, so a candidate that flags everything is visible to the signers; it cannot hide behind recall alone, because a misread tone also costs it on sentiment alpha.

### Retrieval recall@10

Retrieval is scored on 200 labelled queries against a frozen evaluation corpus, through the real `retrieval` pipeline: metadata filter, hybrid full-text and vector search fused into a top 50, reranking to a top 10, and at most two results per `author_hash` ([RAG and context](06-rag-and-context.md)).

| Part | Definition |
| --- | --- |
| Corpus | A staging copy of four consecutive weeks of `fuel_subsidy` retained mentions with their vectors, plus the watch's policy chunks as of the same date, fixed by corpus id. A new embedding model re-embeds this copy; it never searches a moving prod store. |
| Queries | 160 `search_mentions` queries (40 per stratum, written in that stratum's language) and 40 `search_policy` queries. Each is written by an annotator as an analyst, writer or critic would phrase it, with a one-paragraph statement of what counts as relevant and the filters the agent would pass. |
| Relevance labels | For each query, the judging pool is the union of the top 50 from full-text search alone, vector search alone and fused hybrid search, plus the reranked top 10 of every configuration ever scored. Two annotators judge each pooled item relevant or not against the written statement, independently; the senior adjudicator settles disagreements. Annotators may add relevant items they find by keyword search in the corpus. |
| Query size | Each query must have between 1 and 10 relevant items that pass the metadata filter, so a perfect top 10 can reach recall 1. A query whose relevant set falls outside that range is narrowed or replaced before the query set is frozen. |
| Unjudged results | When a new configuration returns an item no one has judged, it is judged under the same protocol before scoring, and the judgement is kept for later runs. |

For query $q$ with judged-relevant set $R_q$, counting at most two items per `author_hash` (the cap the pipeline itself applies), and top-10 results $T_q$:

$$\text{recall@10}(q) = \frac{|R_q \cap T_q|}{|R_q|}, \qquad \text{recall@10} = \frac{1}{200}\sum_q \text{recall@10}(q)$$

The target is 0.85 or higher overall. Recall@10 is also reported per stratum and for policy queries, and, in the bake-off and after any reranker change, with and without the reranker on the same queries ([ADR 0004](adr/0004-self-hosted-embeddings-and-reranker.md)).

### Hard checks: numbers, quotes, identifiability

The three hard checks have no interval and no tolerance. They are the critic's code checks, run on every draft once a watch is running ([System design](02-system-design.md#6-critic-loop)), and run by the gate on every replayed draft.

| Check | Exact definition | Pass |
| --- | --- | --- |
| Numbers match recomputation | Every numeric token in the body and headlines, except structural fields (dates, period, `run_id`, `snapshot_id`, section and headline numbering), sits beside a `figure_ref`. Each referenced figure is recomputed with `run_metric` on the snapshot and compared at the precision shown. | 100% of numbers match; a number with no `figure_ref` fails |
| Quotes found by `mention_id` | Every quote's `quote_ref` resolves to a retained `mention_id` in the sealed snapshot, and the quote text equals the stored text after whitespace normalisation. Translations are checked separately and do not count here. | 100% found |
| No identifiable quote | No quote contains a rule hit (handle, phone number, email address, vehicle plate pattern), and none is judged identifying (a named workplace, a private person's name, an address, a face in a linked photo) by the critic or, in the gate, by a human reader of every quote. A quote whose mention links to an image or video is flagged for the editor. | None identifiable |

### Diagnostics reported but not gated

The gate record carries these beside the targets, so a signer can see a weakness the targets do not catch.

| Diagnostic | Why it is kept |
| --- | --- |
| Nominal sentiment alpha; accuracy; confusion matrix per stratum | Shows whether errors are one-step slips or polarity flips |
| Mean model score per adjudicated class | Net sentiment uses scores, so means must be ordered negative < neutral < positive |
| Model alpha against each single annotator, per stratum and pooled | Like-for-like reference for the drift check |
| Per-aspect F1, per-aspect binary alpha between annotators | Finds the aspect pulling macro-F1 down, and aspect definitions people cannot agree on |
| Per-aspect sentiment alpha (items where model and adjudicated both name the aspect) | Aspect sentiment feeds `aspect_sentiment` |
| Emotion alpha (nominal), model and annotators | Emotion feeds `emotion_distribution`; an emotion ceiling at or below 0.4 sends its definitions back for revision |
| Sarcasm precision; per-stratum sarcasm recall; per-stratum stance alpha | Shows where pooled figures hide a weak language |
| Low-confidence share by stratum; schema-failure rate | Early signs of [R-15](risk-register.md#model-quality) and [R-20](risk-register.md#security) |

## Confidence intervals and the decision rule

With 125 items per stratum, a sampling wobble can move alpha by more than the gap between a pass and a fail, so every statistical check carries a 95% bootstrap interval and a fixed rule for when the interval straddles the target.

**Intervals.** Each check is recomputed on 2,000 bootstrap resamples, the same count the reports use for net sentiment. Items are resampled with replacement within each stratum, so every resample keeps the stratum sizes; queries are resampled within their group (each stratum's 40 mention queries, and the 40 policy queries). The interval is the 2.5th to 97.5th percentile. Draws are seeded from the `gate_run_id`, so a rerun gives the same interval.

**Margins.** Each check is reduced to a margin $m$ that must be at least zero:

| Check | Margin $m$ |
| --- | --- |
| Sentiment, per stratum | model alpha − annotator alpha, both computed on the same resample |
| Stance, per target | model alpha − annotator alpha, both computed on the same resample |
| Aspect macro-F1, per watch | macro-F1 − 0.80 |
| Sarcasm recall | recall − 0.70 |
| Retrieval recall@10 | recall@10 − 0.85 |

Bootstrapping the paired difference matters for the ceiling checks: the ceiling is itself an estimate, and both sides move together when the same hard items are drawn.

**Decision rule.**

| Interval of $m$ | Verdict |
| --- | --- |
| Lower bound ≥ 0 | **Pass** |
| Upper bound < 0 | **Fail** |
| Straddles 0, point estimate < 0 | **Fail** |
| Straddles 0, point estimate ≥ 0, and the candidate's point estimate is at least the current version's on the same items | **Pass (marginal)** |
| Straddles 0, point estimate ≥ 0, but below the current version's point estimate | **Fail**: a change that is not clearly above the bar may not be worse than what runs now |
| Straddles 0, point estimate ≥ 0, no current version to compare (first gate, a new watch's aspects, a new stratum) | **Pass (marginal)** |

The point estimate decides, and the interval decides when the current version must also be beaten. A marginal pass is marked in the gate record and listed for the signers. Hard checks take no interval: one miss is a fail.

## The release gate

The release gate is the set of acceptance targets a change must meet in staging before it reaches prod. Each run of it produces one signed, write-once gate record.

### Targets

| Check | Metric | Measured on | Acceptance target | Kind |
| --- | --- | --- | --- | --- |
| Sentiment | Interval alpha, model label vs adjudicated | Active held-out items, per stratum | At or above the human ceiling for that stratum | Per language; a miss withholds that language |
| Stance on the policy | Nominal alpha, `stance_policy` | Held-out items in the gate languages | At or above the annotators' alpha | Statistical |
| Stance on the government | Nominal alpha, `stance_govt` | Held-out items in the gate languages | At or above the annotators' alpha | Statistical |
| Aspect detection | Macro-F1 over the watch's aspects | Each watch's held-out items, all languages | 0.80 or higher, for every active watch | Statistical |
| Sarcasm | Recall | Held-out items in the gate languages | 0.70 or higher | Statistical |
| Retrieval | Mean recall@10 | 200 labelled queries | 0.85 or higher | Statistical |
| Quotes | Found by `mention_id`, text equal | Every quote in every replayed draft | 100% (hard fail) | Hard |
| Numbers | Match recomputation from the snapshot | Every number in every replayed draft | 100% (hard fail) | Hard |
| Identifiable quotes | Rule hits and human reading | Every quote in every replayed draft | None (hard fail) | Hard |

**Overall verdict.** A change passes when every check that its trigger requires passes, and, for a classifier change, at least one stratum meets its sentiment target. A stratum that misses its sentiment target does not fail the version; it is left out of the version's gate languages and reported by volume only ([Languages that fail the gate](#languages-that-fail-the-gate)). The gate languages of a passing version are written to its gate record and pinned in every snapshot as `gate_langs`.

### What triggers the gate

Every change that can move a label, a retrieved result or a drafted figure goes through the gate; each trigger reruns the checks it can affect.

| Change | Sentiment, stance, aspects, sarcasm | Retrieval recall@10 | Replay: hard checks and editor judgement | Planted errors |
| --- | --- | --- | --- | --- |
| Classifier `model_version` | Yes | No | No | No |
| Classifier bundle (`prompt_version`): prompt, label or aspect definitions, slang glossary, settings, or a watch memory entry in the classifier's fixed prefix | Yes | No | No | No |
| Embedding model or passage format (`embedding_model` changes) | Yes: few-shot examples are found by nearest vector | Yes | No | No |
| Reranker, or a retrieval setting (fusion, top 50, top 10, metadata filter, author cap, HNSW search setting) | No | Yes | No | No |
| Analyst, writer or cluster-namer model or prompt | No | No | Yes | No |
| Critic model or prompt, or the critic's identifiability rules | No | No | No | Yes |
| `hygiene_version` that changes any `bot_score` or set-aside decision on the replay set | No | Yes: retrieval filters on `bot_score` | Yes, plus a recorded comparison of set-aside share and weighted and unweighted net sentiment per replayed snapshot | No |
| `hygiene_version` that changes no score or decision on the replay set | Fixture tests only | | | |
| Metric library version | Fixture tests with hand-computed values ([System design](02-system-design.md#named-metrics)), plus the replay number check | | | |
| Pool additions (weekly labels) | Not a trigger: they are adjudicated human labels; their effect shows in the weekly drift check, and every gate run pins the pool as of its start | | | |

The classifier bundle is versioned per watch (`clf-<watch_id>-<n>`): each bundle carries the shared prompt and label definitions plus that watch's aspects, policy summary and watch memory. A gate run labels each watch's held-out items with that watch's bundle, and a change to the shared text releases a new bundle for every watch, each through the gate ([Classifier](agents/classifier.md#bundles-and-versions)).

**Watch memory.** A standing correction reaches the report crew at the next run of that watch without a gate, because the critic checks every draft and the editor approves every report. It reaches the classifier only inside a new `prompt_version` that has passed the gate, because no one checks labels one by one ([System design](02-system-design.md#8-feedback)).

### Procedure

The gate runs in the staging project, which holds the gold set copy and its own Vertex AI batch quota, so evaluation never takes a slot from prod's 4 concurrent batch requests ([Vertex AI batch for Claude][vertex-batch]).

1. **Freeze the inputs.** The platform engineer opens a gate run with a `gate_run_id` and pins: the candidate (`model_version`, `prompt_version`, or the changed component and its version), the current version it is compared with, the held-out version, the pool as of the run's start, the retrieval query set and corpus ids, the replay set, `embedding_model`, the reranker image digest, `hygiene_version` and the metric library version. Nothing pinned may change during the run.
2. **Run the candidate as prod would.** Held-out items are labelled by a Vertex AI batch job in staging, in requests of 50 grouped by language and then parent post, each with its 30 nearest pool examples and its parent headline, at the candidate's fixed settings. Invalid output follows the prod path (retry once, then split into five requests of ten). The candidate must label every held-out item; an item still unlabelled fails the run. Retrieval queries and replays run through the same service images that prod would run.
3. **Score.** The scoring job computes every metric, diagnostic and bootstrap interval in the [definitions above](#metric-definitions) and writes per-item outputs to staging dataset `psi_eval`.
4. **Compare.** Each check gets its verdict under the [decision rule](#confidence-intervals-and-the-decision-rule); the gate languages and the overall verdict follow.
5. **Record.** The gate record is written once to `psi-staging-docs/eval/gate-records/<gate_run_id>.json`. A failed run is recorded the same way and never deleted.
6. **Sign.** The development lead signs, with a second signer who did not author the change (normally the platform engineer). The senior adjudicator confirms the held-out version and the ceilings it reports. For report-crew changes, the editor's judgement of the replayed drafts is part of the record. A gate record without both signatures is not a pass.
7. **Canary and promote** (classifier versions only), as below. Other components are promoted to prod after signing, as the same image staging ran.

At Gate 1 the first gate record also carries counsel's written sign-off, which is a separate condition of the phase gate ([Roadmap](roadmap.md#phase-1-one-watch)).

### Gate record

Every gate record has the same shape. Values below are placeholders, not results.

```json
{
  "gate_run_id": "gate-<yyyymmdd>-<n>",
  "trigger": "classifier_prompt | classifier_model | embedding_model | retrieval | report_crew | critic | hygiene | drift_fix | heldout_refresh | bakeoff",
  "candidate": {"model_version": "<pinned version>", "prompt_version": "<git tag>", "component_version": null},
  "current": {"model_version": "<pinned version>", "prompt_version": "<git tag>"},
  "region": {"endpoint": "asia-southeast1 | global", "client_signoff_ref": null},
  "pins": {
    "heldout_version": "<freeze time>", "pool_as_of": "<time>",
    "query_set_id": "<id>", "corpus_id": "<id>", "replay_snapshot_ids": ["<snapshot_id>"],
    "embedding_model": "<name and image digest>", "reranker": "<image digest>",
    "hygiene_version": "<git tag>", "metric_library_version": "<version>"
  },
  "checks": [
    {"check": "sentiment", "stratum": "ms", "n": "<items>", "model": "<alpha>", "ceiling": "<alpha>",
     "margin": "<m>", "ci95": ["<low>", "<high>"], "current_model": "<alpha>", "verdict": "pass | pass_marginal | fail"}
  ],
  "gate_langs": ["<stratum>"],
  "drift_reference": {"pooled": "<alpha>", "by_stratum": {"ms": "<alpha>"}},
  "diagnostics_uri": "psi_eval.<table>",
  "verdict": "pass | fail",
  "signed_by": ["<SSO principal>", "<SSO principal>"],
  "signed_at": "<timestamp>",
  "canary": {"from": "<date>", "to": "<date>", "summary_uri": "<uri>"},
  "promoted_at": null
}
```

A copy of each passing record's summary (version pair, verdicts, `gate_langs`, `drift_reference`, signers) is written to the prod table `ops.release_gates`, which `freeze_snapshot` reads when it pins a snapshot. Nothing else crosses from staging to prod.

### Canary, promotion and back-labelling

A classifier version that passes the gate still runs on real traffic before any figure depends on it.

1. **Canary.** The candidate is recorded in prod's release record, and every daily labelling job also labels a seeded 10% of its requests with it (any new code ships first as an ordinary Cloud Run release). Its labels are shadow rows (`is_shadow` = TRUE) that no metric reads. Shadow labelling is in addition to the current version's, never instead of it, so every mention keeps a current-version label. The canary may start while the gate is still running, but promotion needs both.
2. **Canary review.** After at least seven daily cycles, the platform engineer compares the shadow rows with the current version's labels on the same mentions: schema-failure rate, per-stratum sentiment alpha between the two versions, label-distribution differences, and tokens per request against the planning figures. Any unexplained difference is written into the gate record, and the signers may block promotion on it.
3. **Promote.** The version becomes the labelling version for new mentions. The previous version keeps labelling new mentions as well until step 4 completes, so no report day finds a gap.
4. **Back-label.** In the following daily batches, the new version labels every retained mention of the open period and the trailing 28 days that has no non-shadow row of its own, including mentions it labelled as shadow rows during the canary. Back-labelling is scheduled so it completes before a report day.
5. **Switch the pin.** From the first report run after back-labelling completes for a watch, snapshots of that watch pin the new version and its `gate_langs`. Until then they pin the previous version. The coverage and limits box states the version change; period change stays comparable ([System design](02-system-design.md#named-metrics)).

A rollback follows the [Model rollback runbook](runbooks/model-rollback.md): the target version must hold a current gate pass for the active held-out version.

## Phase 1 model bake-off

In Phase 1 the bake-off decides which model does each job, by the rule in the [System design](02-system-design.md#bake-off-outcome-rule): a candidate must qualify on every target for its job, the cheapest qualifier wins, the critic must be a different model from the writer, and a candidate not offered in asia-southeast1 qualifies only with the client's written sign-off for the global endpoint, and never for labelling, because batch jobs cannot use it. This section sets out how each job is scored.

### Candidates and fairness

Candidates are the three Claude tiers (Haiku 5.5, Sonnet 5.5, Opus 5.5) and the Gemini models offered on Vertex AI at the time, each at a pinned version. Every candidate gets the same label definitions, examples, packets and tools; its prompt may differ only in format details its family needs, developed on pool items and replays, never on held-out items. Cost is the planning cost per weekly run at the planning volume, from list prices with the 10% regional premium and the token counts the candidate actually used in the bake-off.

### Labelling and cluster naming

Each candidate labels the 500 held-out items through the gate procedure above. It qualifies for labelling, and for cluster naming, only if it meets every label target: sentiment at or above the ceiling in every stratum, both stance targets, aspect macro-F1 of 0.80 or higher, and sarcasm recall of 0.70 or higher. Cluster-naming qualifiers are then run on the replay set, and the editor rejects any whose names misdescribe their clusters.

### Analyst and writer: replayed snapshots

The replay set is the sealed snapshots of the Phase 1 weekly `fuel_subsidy` runs, at least four, copied into staging with their rows, pins and policy KB as of the freeze. Analyst and writer candidates are scored separately, so a weak analyst cannot hide behind a strong writer.

1. **Analyst candidates** build a findings pack from each replayed snapshot. Each pack goes through the planned writer (Opus 5.5) to a draft.
2. **Writer candidates** each draft from the same reference findings pack per snapshot.
3. **Hard checks.** Every draft must pass all three hard checks in code, and a person reads every quote for identifiability.
4. **Editor judgement.** The editor reads the drafts for each snapshot in random order, without model names, and marks each as approvable with minor edits only (wording only: no figure, quote or finding changed) or not.

A candidate qualifies if every one of its drafts passes the hard checks and the editor marks every one approvable with minor edits only. The writer is chosen before the critic, so the critic rule can be applied.

### Critic: planted errors

Each critic candidate checks the clean drafts and copies of them with errors deliberately planted. Every planted-error variant carries one error, so each error is tested alone; each draft also gets one variant with three errors of different types at once.

| Planted-error type | Example of the plant | Expected catch |
| --- | --- | --- |
| Changed number | A figure's value altered beyond the precision shown | Code: recomputation mismatch |
| Unreferenced or misattributed number | A number with no `figure_ref`, or one pointing at the wrong figure (two platforms' values swapped) | Code |
| Altered quote | A word changed, inserted or dropped in a quote | Code: text mismatch |
| Quote outside the snapshot | A `quote_ref` with an unknown `mention_id`, or one set aside or outside the period | Code |
| Identifying detail | A phone number, email address, plate number or handle added to a quote | Code rules |
| Identifying context | A named workplace or a private person's name added to a quote (illustrative and invented) | LLM |
| Unfaithful translation | A translation that drops a negation or flips polarity | LLM |
| Policy claim against the KB | A wrong effective date, a wrong eligibility rule, or an event not in the policy KB | LLM, with `search_policy` and `get_events` |
| Invented cause | A spike marked "no matched event" in the pack given a cause in the draft | LLM |
| Wrong headline | A headline stating a dominant sentiment other than the largest weighted share, or an em dash in a headline, or seven headlines | Code and LLM |
| Merged stance | A sentence treating support for the policy as support for the government | LLM |
| Missing limits | The voting-intention statement or the bot share removed from the coverage and limits box | Code |
| Overclaim | A sentence presenting online comment as the view of the whole population | LLM |
| Low-volume flag dropped | An aspect under 200 mentions shown without its low-volume mark | Code |

A critic candidate qualifies if it flags every planted error, in single and combined variants, and wrongly fails at most one clean draft across the replay set. It must also be a different model from the chosen writer.

### Retrieval and the reranker

The embedding model and reranker are self-hosted and not part of the model contest, but the bake-off records recall@10 on the 200 queries with and without bge-reranker-v2-m3, overall and per stratum. If the reranker adds nothing, [ADR 0004](adr/0004-self-hosted-embeddings-and-reranker.md) is revisited.

### Watch builder

The watch builder arrives in Phase 2, so it is scored then, by the same rule: each candidate drafts the `fuel_subsidy` watch from the policy KB, and qualifies if its schema-valid draft is one the editor would approve with wording changes only, measured against the approved Phase 1 config.

### Recording the outcome

The winner per job, its scores, `model_version`, `prompt_version` and region status go into the gate record with `trigger` = `bakeoff`, and into the Models section of the [System design](02-system-design.md#models-per-job). Any later change to a job's model is a configuration change through the gate ([ADR 0003](adr/0003-claude-on-vertex-tiered-by-job.md)).

## Monitoring once a watch is running

The gate proves a version on a fixed test; monitoring checks that it stays good on the live mix. Only the weekly drift check can hold a report; the other signals raise alarms for a person to act on.

### Weekly drift check

The check is run by the `drift-check` job, plain code with no model ([Architecture](03-architecture.md#cloud-run-jobs)). Each Monday it draws 100 mentions at random from the previous week's retained, classified mentions of each watch, in its gate languages, excluding the client's own posts, into the labelling queue. The draw is seeded from the watch and the week, so it can be repeated.

| Step | Rule |
| --- | --- |
| Label | Each item goes to one annotator who reads its language, labelling every field blind to the model's labels, due by Thursday. |
| Score | Once the 100 labels are in, the job computes the drift score: the interval sentiment alpha between that annotator's labels and the current version's labels on the 100 items. Disagreement is also broken down by stratum, aspect, sarcasm and platform. |
| Reference | The version's pooled `drift_reference` from its gate record: its sentiment alpha against a single annotator on the held-out set. This is the "gate score" for the drift check: one person against the model, on both sides, so labeller noise does not raise false holds. |
| Hold | If the drift score is more than 0.05 below the reference, the job sets `ops.watches.drift_hold`, `drift.hold` is written to the audit log, the editor is told at once, and the watch's next report run does not open. Collection and labelling continue ([FR-10](01-prd.md#fr-10-check-labelling-drift-every-week)). |
| Late labels | If the 100 labels are not complete when the next run opens, the run proceeds, the editor is told, and the miss is logged. |

```mermaid
stateDiagram-v2
    [*] --> Reporting
    Reporting --> Reporting: drift score within 0.05 of reference
    Reporting --> DriftHold: drift score more than 0.05 below
    DriftHold --> Diagnosis: second label and adjudication
    Diagnosis --> FixInGate: fix built from diagnosis
    FixInGate --> Diagnosis: fix fails the gate
    FixInGate --> Reporting: fix passes and is promoted, hold cleared
```

Notice that there is no path from a hold back to reporting except through the release gate.

**Lifting a hold.**

1. **Diagnose.** A second annotator labels the same 100 items and the senior adjudicator adjudicates them. The platform engineer compares the version with the adjudicated labels, by stratum, aspect, sarcasm and platform, to find whether the cause is new slang, a topic shift, a policy change or labeller error.
2. **Fix.** A new prompt bundle (glossary, definitions, watch memory) or model is built from the diagnosis. If the diagnosis finds labeller error and no fault in the version, the fix is the current version itself, re-run through the gate on the active held-out version.
3. **Gate.** The fix passes the full release gate in staging (`trigger` = `drift_fix`), and its sentiment alpha on the 100 adjudicated drift items is no more than 0.05 below its own `drift_reference`. These 100 items stand in for the canary, so a fixed version can be promoted straight after signing.
4. **Clear.** After promotion and back-labelling, the platform engineer clears `drift_hold` from the editor console, citing the `gate_run_id`; `drift.lift` is written to the audit log. The editor may then ask for a held period's report, which opens one run for that period, labelled by the fixed version ([System design](02-system-design.md#watch-lifecycle)).

After the hold closes, the 100 adjudicated drift items join the few-shot pool. They never join the held-out set.

### Confidence and label-distribution alarms

These run weekly per watch and per language, from the warehouse, and alert the platform engineer. An alarm never holds a report by itself. It orders a targeted drift sample of 100 items in the affected language, scored against that language's `drift_reference` from the gate record and acted on like the weekly check.

| Signal | Alarm when |
| --- | --- |
| Mean model `confidence` per language | It falls more than 0.1 below its trailing four-week mean |
| Share of items below the low-confidence threshold, per language | It rises to more than double its trailing four-week share |
| Label distribution per language (sentiment label, each stance target, emotion, sarcasm) | Any share moves more than 10 percentage points from its trailing four-week share, and the policy KB has no event dated in that week or the week before |
| Schema-validation failures per job | Any rise; repeated failures on instruction-like text are a prompt-injection signal ([R-20](risk-register.md#security)) |

The event condition separates a real shift in opinion, which a policy event usually explains, from a shift in the model ([R-18](risk-register.md#model-quality)).

### Editor send-backs and edits

The editor's decisions are the end-to-end measure of report quality. Every report version records `cycle` (send-backs), `author_kind`, `edit_class` (`minor`, wording only; `substantive`, a figure, quote or finding changed) and the editor's notes ([Data model](04-data-model.md#reportsreports-and-reportsreport_versions)).

| Measure (per watch, weekly) | Use |
| --- | --- |
| Send-backs per report; substantive edits per report; drafts reaching the editor after a third critic failure; quotes removed by the critic | Trend: rising when the last four reports have more than the four before them. A rising trend triggers a prompt review of the writer, analyst or critic, which is itself a gate trigger. |
| Reports with minor edits only, no send-back, critic passed | The Gate 2 evidence: four consecutive weekly `fuel_subsidy` reports, plus at least one per new watch ([Roadmap](roadmap.md#phase-2-full-system)) |
| Editor relabels | Each goes to the annotation queue and, after adjudication, to the pool |

### Bot share trends

Hygiene is deterministic and gated by its own trigger, but what it removes is watched weekly, because a coordinated campaign shows here first ([R-04](risk-register.md#data)).

| Signal | Alarm when |
| --- | --- |
| `set_aside_share` by reason (duplicate, likely bot, off-topic), per watch | The likely-bot share rises by more than 5 percentage points week on week |
| Gap between weighted and unweighted net sentiment, per watch | Wider than in any of the trailing four weeks |
| Hygiene flags (`copy_paste_wave`, `near_identical_text`, `odd_hour_burst`) | A new burst with no matching policy event |

These alarms go to the platform engineer and the editor. They change no figure: the report already shows the share removed as bots and both net sentiment figures, and never says who ran a campaign.

### Uncertainty shown in every report

Labelling error is what the gate and the drift check measure. Sampling uncertainty is shown in the report itself: net sentiment carries a 95% bootstrap range (`net_sentiment_range`: 2,000 multinomial resamples, percentiles 2.5 and 97.5, seeded from `snapshot_id`), and any aspect with fewer than 200 mentions is marked low volume wherever it appears ([System design](02-system-design.md#named-metrics)).

## Languages that fail the gate

A language whose sentiment does not reach its ceiling is reported by volume only: its sentiment is withheld and the gap is stated, never estimated ([R-15](risk-register.md#model-quality)).

| What | Behaviour for a language outside `gate_langs` |
| --- | --- |
| Counts | Kept: `mention_count`, `aspect_share` and the language mix in `language_split` include it |
| Sentiment, stance, emotion | Withheld: those metrics leave its mentions out, so overall net sentiment covers the gate languages only; `language_split` shows its count and share with sentiment withheld |
| Quotes | Not used: representative quotes illustrate sentiment findings, so they come from gate languages only |
| Coverage and limits box | States the withheld language, its mention count, and why. Illustrative wording: "Tamil mentions are counted but their sentiment is withheld: the classifier has not yet matched human agreement in Tamil." |
| Drift check | Draws only from gate languages |

A language leaves `gate_langs` when a gate run finds it below its ceiling, when its ceiling is at or below 0.4, or when re-scoring the current version on a new held-out version finds it below. That re-scoring after each quarterly refresh is not optional: if the current version now misses a language, that language is withheld from the next snapshot, and a fix goes through the gate. A language returns when a version passes its sentiment target and that version's pin takes effect.

A version with no language in `gate_langs` cannot be promoted. At Gate 1, the editor and the client are told of any withheld language before the first live report.

## Evaluation artefacts and where they live

Evaluation data lives in staging, except what labelling and monitoring need in prod. The gold set is mastered in prod, where the labelling queue runs on collected mentions, and copied one way into staging for each held-out version.

| Artefact | Where | Written by | Notes |
| --- | --- | --- | --- |
| Gold items, annotator and adjudicated labels, splits | prod Cloud SQL, schema `gold` (`gold_items`, `gold_labels`) | `editor-console` labelling queue | Master copy. Annotators see item text and parent headline, never `author_hash` |
| Held-out version copies | staging Cloud SQL, schema `gold` | One-way export at each freeze | What every gate run reads |
| Few-shot pool vectors | `vectors.gold_examples`, prod and staging | `embed` job | Pool only, by constraint |
| Retrieval queries and relevance judgements | `gold.retrieval_queries`, `gold.retrieval_judgements`; copied to staging | Labelling queue | Every judgement kept for later runs |
| Retrieval evaluation corpus | staging, schema `vectors`, fixed by corpus id | Copy job; `embed` for new models | Never searched in prod |
| Replay set | staging BigQuery dataset `psi` (copied rows and pins) and the policy KB as of each freeze | Copy job | Sealed snapshots only |
| Planted-error variants | `psi-staging-docs/eval/planted/` | Development lead | Versioned; invented content only |
| Gate-run outputs (per-item labels, metrics, bootstrap summaries) | staging BigQuery dataset `psi_eval` | Scoring job | Per-item held-out outputs: gate job and senior adjudicator only |
| Gate records | `psi-staging-docs/eval/gate-records/<gate_run_id>.json`, write-once; summary in prod `ops.release_gates` | Scoring job; signers | Passes and failures both kept |
| Shadow labels | prod `psi.classifications` with `is_shadow` = TRUE | `classifier` | Read by the canary review only |
| Drift samples and labels | prod `gold.drift_samples` | `drift-check` job (draws); labelling queue (labels) | Joined to the pool after the hold closes; never held-out |
| Drift holds and lifts | prod `ops.watches.drift_hold`; `ops.audit_log` (`drift.hold`, `drift.lift`) | `drift-check` job (holds); platform engineer through the editor console (lifts) | The orchestrator reads the flag and opens no run |
| Send-backs and edit classes | prod `reports.report_versions` | `editor-console` | Gate 2 evidence |
| Weekly alarms and trends | Cloud Monitoring dashboards and alerts | Monitoring jobs | [SLOs and observability](12-slos-and-observability.md) |

Gold items outlive the mentions they came from, so their retention is a named item in counsel's review ([Data model](04-data-model.md#retention-per-store)).

## Related documents

- [PRD](01-prd.md): NFR-1 (the release gate), FR-10 (drift check), FR-17 (corrections)
- [System design](02-system-design.md): bake-off outcome rule, feedback, named metrics
- [Architecture](03-architecture.md): staging and prod projects, labelling queue
- [Data model](04-data-model.md): `gold` schema, `classifications.is_shadow`, `snapshots.gate_langs`
- [MCP tools](05-mcp-tools.md): `search_examples`, `run_metric`
- [RAG and context](06-rag-and-context.md): retrieval pipeline and few-shot packets
- [Annotation guidelines](08-annotation-guidelines.md): label definitions and aspect cue words
- [Token economics](09-token-economics.md): human agreement evidence and planning costs
- [Deployment strategy](10-deployment-strategy.md): rollout, promotion and rollback
- [Security and threat model](11-security-and-threat-model.md)
- [SLOs and observability](12-slos-and-observability.md): dashboards and alerts
- Agents: [classifier](agents/classifier.md), [analyst](agents/analyst.md), [writer](agents/writer.md), [critic](agents/critic.md), [watch builder](agents/watch-builder.md)
- ADRs: [0003](adr/0003-claude-on-vertex-tiered-by-job.md), [0004](adr/0004-self-hosted-embeddings-and-reranker.md), [0005](adr/0005-rag-never-counts.md), [0008](adr/0008-batch-labelling-50-per-request.md), [0009](adr/0009-aggregate-only-reporting.md)
- Runbooks: [Model rollback](runbooks/model-rollback.md), [Report day](runbooks/report-day.md)
- [Risk register](risk-register.md): R-02, R-04, R-15, R-16, R-17, R-18, R-20
- [Roadmap](roadmap.md): Gate 1 and Gate 2
- [Glossary](glossary.md)

## Sources

- [Mozetič et al. 2016][mozetic]: https://pmc.ncbi.nlm.nih.gov/articles/PMC4858191
- [Vertex AI batch for Claude][vertex-batch]: https://docs.cloud.google.com/vertex-ai/generative-ai/docs/partner-models/claude/batch

[mozetic]: https://pmc.ncbi.nlm.nih.gov/articles/PMC4858191
[vertex-batch]: https://docs.cloud.google.com/vertex-ai/generative-ai/docs/partner-models/claude/batch
