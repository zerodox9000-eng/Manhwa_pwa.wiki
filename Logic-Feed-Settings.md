# Logic feed settings

LIST feeds use saved rules to select and sort titles from the current catalogue.

## How the feed looks

- Name and description identify the feed.
- Grid sets the number of covers per row. Some feeds have separate phone and desktop settings.
- Turn on Show rank to put the feed position on each cover.
- Turn on Show cover stats to display up to three numbers on each cover.

Hiding cover stats preserves the selected metrics. Turning the strip back on restores them. If the source does not provide a saved metric, the editor substitutes a compatible one such as Year.

## Sources

The source choices are independent:

- AniList includes records linked to AniList.
- Non-AniList includes MangaBaka records without that link.
- OEL includes records marked as original English-language titles.

Changing sources removes filters that only work with AniList. Compatible display choices remain.

## Add sorting

Add sorting uses MangaBaka IDs to put newer listings first. It works with AniList, Non-AniList, and OEL feeds.

Titles in an Add feed need a real cover and at least one detail tag. The built-in sensitive-content exclusions still apply. Non-AniList titles also need a MangaUpdates source. OEL titles do not need that link; their catalogue type identifies them.

A real cover served through Anime-Planet or another proxy counts. A MangaBaka missing-cover placeholder does not.

## Filters

Presets cover common ranges. Advanced allows exact values. Available filters depend on the source and include:

- status, year, and chapter ranges
- confirmed release and completion periods
- popularity, favourites, Fan Rank, score, and percentile ranges where the source provides them
- tags, genres, themes, and content ratings
- official English link availability

Confirmed-date filters ignore estimated dates. Multiple ranges for the same metric are alternatives. Filters for different metrics apply together.

## Sorting

Sort fields have a priority order. The second field breaks ties in the first, and later fields break remaining ties. Most fields use high-to-low or low-to-high; Add sorting uses newest or oldest.

## Save or cancel

Save applies the draft. Cancel keeps the existing rules. [Settings](Settings) can export a backup before a larger set of feed changes.

---

Previous: [Feeds](Feeds) · Current: **Logic feed settings** · Next: [MY LIST](My-List)
