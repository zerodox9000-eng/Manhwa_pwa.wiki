# Fan Rank

Fan Rank compares how many people favour a title with how many people have it in their AniList activity.

## The signals

- Popularity percentile shows how widely known a title is among the eligible AniList-mapped manhwa catalogue.
- Fan Rank shows where its engagement result sits against that same catalogue.
- A popular title can have a low Fan Rank, and a less popular title can have a high one.
- Underrated score is Fan Rank minus popularity percentile where the metric applies. A positive result means engagement is stronger than reach would suggest.

## The starting ratio

The raw ratio is:

`Fan% = favourites / popularity * 100`

For example, 820 favourites and 10,134 popularity gives a raw Fan% of about 8.1%.

The app then applies confidence handling and compares eligible titles as a percentile. The number shown in Aeon is therefore not a raw ratio and can change when the catalogue or AniList data changes.

Fan Rank is available only when the record has the statistics needed for it. Other sources use compatible metrics instead.

## Catalogue distributions

These charts show the current catalogue's value bands. They are reference material, not fixed ratings. A library update can change the counts and shape.

![Popularity distribution](assets/popularity-distribution.svg)

![Favourites distribution](assets/favourites-distribution.svg)

![Fan percentage distribution](assets/fan-percent-distribution.svg)

---

[Previous: Sharing and backups](Sharing-and-Backups) · [Start here](Start-Here) · [Next: Sensitive content](Sensitive-Content)
