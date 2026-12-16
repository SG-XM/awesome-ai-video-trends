# How Radar checks a format

We sample public examples that teach a repeatable creative choice. A pitch must identify the action, the element a creator could change and a public source that supports the description. A single example can document a technique. Coverage is selective and biased toward accessible, indexed material.

## Daily review (UTC)

1. Each day, check new submissions and the public sources below. Look for the oldest dated example we can document and a second source that adds context. Compare post IDs to catch reposts and shared references.
2. Review tracked posts for public counters. Prefer direct readings. If access fails, record only what a permitted public source exposes. Leave missing fields empty. Skip an unchanged cached result. Never turn a failed check into a zero.
3. Add a row for each new reading in both observation files. Keep prior readings, including decreases. For a correction, document the affected post, field, previous value, replacement and evidence in the pull request. Explain material revisions on the format page.
4. Update the format files, individual notes and both reader guides together when the evidence changes. Verify the links and file pairs before merging. Publish only meaningful changes. A quiet day needs no release. An automated review is scheduled daily at 10:30 UTC. Gaps in the record are possible.

## Source whitelist

| Public source | Allowed use | Limits |
|---|---|---|
| YouTube watch pages, TikTok video pages and Instagram Reels | A specific upload, its displayed date and visible counters | Use a permanent post URL. Attribute creator descriptions. |
| Public search index entries for those same URLs | Dated metadata or cached counters tied to an exact ID | Identify the method and preserve any crawl-age label. A snippet with ambiguous attribution is unusable. |
| YouTube Culture & Trends, TikTok Newsroom | Dated platform commentary and examples | An article date belongs to the article. |
| AI Trend Club, DoTheTrend, EveryAITrend, MakeViral | Published template mechanics, input requirements and links for follow-up | Exclude vendor estimates, claimed origins and popularity figures. |

MakeViral describes the sequence of gestures and scene changes in public text, including routines outside our own catalog. We use it only for those mechanics. EveryAITrend maintains Radar and is a first-party source for its own templates. Two listings can describe the same reference clip. Neither listing establishes independent adoption.

Group copies by the action and payoff, even when a title, cast or setting changes. For example, La Mansión VIP and Queremos Contenido name the same kitchen routine. The New Year handshake, burning digits and sunrise walk have distinct actions. A template review date records access only. Leave publication, earliest evidence, origin and breakout fields empty without separate qualifying evidence.

Propose additions to this list with a justification before using them. Exclude private groups, leaked material, account-only dashboards, generated summaries and reuploads presented as originals.

## Dates and claims

- **Posted** belongs to one platform ID. Preserve the displayed calendar day. Do not infer a timezone or decode a date from the ID.
- **Earliest public evidence** is the earliest dated public example or report in our cited sample. An earlier source can move it back. An undated page has only a review date.
- **Origin** requires a documented creation account plus independent corroboration and a search for earlier examples. Credit an uploader only for the cited upload.
- **Breakout** requires dated evidence of wider adoption across independent creators, with a stated window, baseline and method in the note. One large counter or a platform feature is insufficient.
- **Observed** describes what a source actually says or shows. Mark hypotheses as such. Creative angles are editorial suggestions. We have no comparable growth series for a leaderboard.

## Data contract

[Formats](data/trends.json) and [post observations](data/observations.json) are UTF-8 arrays with matching CSV columns. Join by stable **slug**, also the filename under [trends](trends/). Each format has one evidence URL and an optional context URL. Use `template_description` for one public template and `template_descriptions` for a pair. Leave both context fields empty when there is no second source. The context date refers to that second source. The source type identifies how the pair was reviewed. A format can have zero tracked posts.

The observation key is (platform, post_id, reviewed_on, method), with at most one reading per method per post per UTC day. Keep IDs as text. Dates use YYYY-MM-DD. **reviewed_on** records when we read the source. **measured_at** is an ISO 8601 UTC timestamp for a known measurement instant. For direct checks use method **direct** and record the capture time. For **indexed_metadata**, retain the index age label verbatim and leave unknown measurement times empty.

**views** and **likes** are separate counts on that single upload. Store only explicit integers and preserve real zeros. Never expand abbreviated counts, mix snapshots, substitute channel totals or add across uploads. JSON null and blank CSV cells mean unknown. Compare only direct readings of the same counter on the same platform ID with known elapsed time. Cached readings cannot support daily growth.

The root [trends.csv](trends.csv) remains the 13-template shot planner with its original columns and campaign URLs. Its checked_on field covers template specifications.
