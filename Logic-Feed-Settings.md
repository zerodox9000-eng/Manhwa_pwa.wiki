# Logic feed settings

Logic feeds calculate their members from the catalogue. The saved rules decide which titles appear and how they are ordered.

## Display options

- Name and description identify the feed.
- Grid controls the number of covers in a row. Phone and desktop choices are kept separately where the feed supports both.
- Show rank adds the feed position to each cover.
- Show cover stats adds the selected stat strip to covers. You can choose up to three metrics.

Turning cover stats off hides the strip. Re-enabling it restores the last selected metrics. If a saved metric does not fit the selected source, the editor uses a compatible metric such as Year instead of silently turning the feature off.

## Sources

The source choices are independent:

- AniList titles use AniList-linked records.
- Non-AniList titles use the MangaBaka catalogue outside AniList.
- OEL titles use records marked as OEL in the catalogue.

Changing source removes filters that only make sense for AniList and keeps compatible settings. It should not reset unrelated display choices.

## Add sorting

Add sorting lists titles by MangaBaka ID, newest first. It is available for AniList, Non-AniList, and OEL feeds.

Every Add feed requires a real exported cover and at least one detail tag. The shipped sensitive-tag exclusions still apply. Non-AniList candidates also need a MangaUpdates source. OEL candidates are identified by their OEL catalogue type and do not need a MangaUpdates link.

Anime-Planet and other real proxy covers count as real covers. A MangaBaka missing-cover record does not.

## Filters

Use the visible presets for common ranges, or open Advanced for exact values. Available filters depend on the selected source and can include:

- status, year, and chapter ranges
- confirmed release and completion periods
- popularity, favourites, Fan Rank, score, and percentile ranges where the source provides them
- tags, genres, themes, and content ratings
- official English link availability

Estimated dates do not satisfy confirmed-date filters. Multiple ranges for one metric are alternatives. Different metrics apply together.

## Sorting

Add sort fields in priority order. The first field breaks the largest number of ties, then the next field is used. Direction is high-to-low or low-to-high, except Add sorting, which uses newest or oldest wording.

## Save safely

Save applies the draft. Cancel keeps the previous saved rules. For a large feed change, export a backup first from [Settings](Settings).

---

Previous: [Feeds](Feeds) · Current: **Logic feed settings** · Next: [MY LIST](My-List)
