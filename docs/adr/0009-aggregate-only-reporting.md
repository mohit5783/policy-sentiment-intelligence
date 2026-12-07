# ADR 0009: Aggregate-only reporting, enforced in tools

*Status: Development in progress · Not yet deployed · Deployment plan complete · Last updated: December 2026*

**Decision status:** Accepted, December 2026

PSI cannot tell anyone who wrote a comment, because no part of it holds that information or a tool that returns it. Authors exist only as a salted `author_hash` made at ingest; no tool returns a username, no feature answers "who said this", and the critic removes any quote that would identify its writer. The rule is enforced in storage and tools, so it holds even when someone asks the system to break it.

## Context

PSI reads public comment about government policy for a public-sector client. That is the setting in which pressure to identify critics is most likely and most harmful (R-09, exposure 15). The constraint in the PRD is aggregate reporting only: no lists, profiles or look-ups of members of the public (NFR-4).

A rule written only in a policy document holds only while every person with access chooses to follow it. Reports also need quotes: a representative comment explains a shift in sentiment better than a figure alone (FR-13). And hygiene needs some notion of "the same account" to see posting rates and copy-paste waves across accounts (FR-8).

How Malaysia's PDPA applies to the vendor operating PSI is for counsel, whose sign-off is a go-live gate (R-08). This ADR fixes the design's side of that.

## Decision

The red lines are enforced in code, layer by layer:

| Layer | Rule |
| --- | --- |
| Ingest | Collectors replace author identifiers (handle, display name, profile URL, user id) with `author_hash`, and `@handle` tokens inside text with `@user`, before a payload is written. The salt lives in Secret Manager, readable only by the ingest service accounts. No handle or display name is stored anywhere in PSI. |
| Storage | `author_signals` hold only account age, follower bucket and posting rate, for bot scoring. |
| Tools | Every MCP tool returns `author_hash` only. No tool takes or returns a username. No MCP server exposes the raw bucket. |
| Features | No feature answers "who said this"; no list, profile or search of individuals. A watch tracks a policy, never a person. Editor drill-down (Phase 3) uses the same tools and offers no path from one account to its other mentions. |
| Evidence | Retrieval returns at most two results per `author_hash`, so one account cannot fill the evidence. |
| Quotes | Quotes carry no names or handles. The analyst picks them; the writer never sees raw comments. The critic removes any quote that identifies its writer (a named workplace, a plate number, a face in a linked photo); a quote whose mention links to an image or video is flagged for the editor. |
| Actions | The system reads only. It never posts, replies, reports or flags. |
| Audit | Every MCP call, model call and report version is logged with its `run_id`. |

A request to identify an individual, from anyone, is declined in writing and referred to counsel, and triggers an out-of-cycle risk review ([Risk register](../risk-register.md)).

## Alternatives considered

| Alternative | What it offers | Why rejected |
| --- | --- | --- |
| Policy-only enforcement | Same rules on paper; tools free to return handles for debugging or drill-down | The capability would exist, and a capability can be used by a later admin, a changed requirement or a compelled request. Code that cannot return a handle needs no one to refuse. |
| Store handles behind access controls | Lets a small group resolve a hash when there is a stated need | It is still a capability to identify, and access controls can be widened, compelled or misused. Holding handles also raises the personal-data weight of the whole store, which counsel must then justify. |
| Drop quotes entirely | No quote can identify anyone | Reports lose their best explanation of why sentiment moved, and the editor loses a way to judge whether labels match what people said. Quotes are kept, de-identified and checked. |
| k-anonymity threshold on quotes: show a quote only when at least k other accounts express similar sentiment | A count-based guard that a quote reflects a shared view | Not adopted. k-anonymity guards against linking records through shared attributes; a quote's risk sits in its own text (a workplace, a plate number) and in the fact that verbatim public text can be searched, neither of which a count of similar accounts reduces. A similarity threshold would also add a tunable judgement and suppress quotes from low-volume languages first, where reports already have the least voice (R-15). Representativeness is handled instead: quotes come from the analyst's clusters, retrieval caps two results per `author_hash`, and aspects under 200 mentions are marked low volume. Revisit if reports are ever distributed beyond named client recipients. |

## Consequences

Positive:

- Some investigative questions are impossible by design: "who is behind this", "list the top critics", "what else did this account post". That is the point; PSI answers what the public thinks, not who thinks it.
- A compelled or improper request meets a system that cannot comply, which protects members of the public and the people operating PSI (R-09).
- The stored data is public posts with salted-hash authors, which supports the residency case (R-10) and the PDPA review (R-08).

Negative:

- Bot detection works without identities beyond hashes. Hygiene sees posting rate, account age and near-identical text across hashes, but cannot check an account's history elsewhere, so campaigns run from aged accounts posting varied text can pass (R-04). Reports state the share removed as bots and never name a source.
- A verbatim quote of a public post can be searched back to its author on the platform. The critic removes identifying content, and the approved report goes only to named recipients through a sign-in link that expires after 30 days, with every view logged; the residual risk is accepted and stays under review (R-13).
- Two paths sit outside every agent: anyone holding the salt could hash a known account's platform user id and search for it, and the raw bucket holds full payloads apart from author identifiers and in-text handles. Both are closed by access, not by design, so salt reads and raw bucket reads are watched.
- Changing the salt would break the continuity of hashes that hygiene relies on, so it is a planned migration, not a routine rotation.
- Engineers debugging a bad label cannot look up the account; they work from `mention_id` and text.

## How we will know it is working

| Check | Expected | Linked to |
| --- | --- | --- |
| Identifiable quotes in the release gate | None (hard fail) | NFR-1, [Evaluation plan](../07-evaluation-plan.md), R-13 |
| Contract test on every MCP tool response schema | No handle, display name, profile URL or user id field | [MCP tools](../05-mcp-tools.md), R-09 |
| Raw bucket and salt reads by any principal other than the ingest service accounts | None, alerted if seen | R-09, R-21 |
| Critic removals and editor quote trims per report | Logged; a rising trend triggers a review | R-13 |
| Requests to identify individuals | Each declined in writing, referred to counsel and logged | R-09 |
| Evidence sets with more than two items from one `author_hash` | None | NFR-4 |
| Any write call to a platform API | None | NFR-5 |

## Related documents

- [PRD](../01-prd.md), [Data model](../04-data-model.md), [MCP tools](../05-mcp-tools.md)
- [RAG and context](../06-rag-and-context.md), [Security and threat model](../11-security-and-threat-model.md)
- [Critic agent](../agents/critic.md), [Hygiene agent](../agents/hygiene.md), [Analyst agent](../agents/analyst.md)
- [Evaluation plan](../07-evaluation-plan.md), [Risk register](../risk-register.md), [Roadmap](../roadmap.md)
- [ADR 0005](0005-rag-never-counts.md), [ADR 0006](0006-a2a-between-agents-mcp-for-tools.md), [ADR 0007](0007-deterministic-orchestrator-and-hygiene.md)

## Sources

This ADR rests on no external facts. Its rules come from the [PRD](../01-prd.md) (NFR-4, FR-8, FR-13) and the [risk register](../risk-register.md) (R-04, R-08, R-09, R-13).
