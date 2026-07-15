# Fan Rank

## In plain terms

Fan Rank compares a title's favourites with its popularity. It is similar to comparing likes with views on a YouTube video. It shows how strongly the audience engaged compared with how many people viewed the title.

Popularity and engagement are different signals:

- **Popularity percentile** shows how widely known the title is compared with other eligible AniList-mapped manhwa.
- **Fan Rank** shows where the title's favourites-to-popularity engagement result falls in that same eligible catalogue.
- A high popularity value does not automatically mean a high Fan Rank.
- **Underrated score** is Fan Rank minus popularity percentile when the title is in the app's popularity range for that metric. A positive result means engagement is stronger than the title's reach would suggest.

## Basic calculation

The starting ratio is:

`Fan% = favourites / popularity * 100`

For example, a title with 820 favourites and 10,134 popularity has a Fan% of about 8.1%.

The app then uses its confidence-adjusted engagement score and ranks eligible titles as a percentile. The displayed Fan Rank is therefore not just the raw ratio. It is the title's relative position across the AniList-mapped manhwa catalogue with the required statistics.

## Current distribution

These charts use the whole catalogue export generated on **2026-07-15**. They include 8,901 titles with popularity, favourites, Fan Rank, and popularity percentile values. The catalogue can change, so the distribution can change after a library update.

![Fan Rank distribution across the whole catalogue](https://github.com/zerodox9000-eng/Manhwa_pwa/wiki/assets/fan-rank-distribution.svg)

*Fan Rank distribution by percentile band.*

![Fan Rank and popularity comparison](https://github.com/zerodox9000-eng/Manhwa_pwa/wiki/assets/fan-rank-popularity-comparison.svg)

*Average Fan Rank by popularity percentile band. This is a catalogue summary, not a prediction for an individual title.*

## Examples from the current catalogue

The examples below are safe normal-catalogue entries. They are AniList-mapped, have no BL, GL, Yaoi, Yuri, Smut, or Hentai tag family, and all have a Fan Rank of at least 90%. They are spread across different popularity percentile bands.

| Title | Fan Rank | Popularity percentile | Popularity | Favourites |
| --- | ---: | ---: | ---: | ---: |
| I'm Trying to Become the Dark Duke's Family | 93% | 48% | 154 | 7 |
| 3X3! | 98% | 59% | 272 | 20 |
| Maru is a Puppy | 99% | 69% | 476 | 54 |
| The Students of Illip Arts High | 99% | 78% | 825 | 59 |
| Phantom Whispers | 100% | 87% | 1,580 | 131 |
| Jib-i Eopseo | 100% | 98% | 7,861 | 1,131 |

The values above are a snapshot. They are not permanent ratings and can move when the catalogue or AniList statistics change.

## Formula notes

The raw ratio, percentile meanings, and underrated-score relationship above are the parts exposed by the app's data and code. The app also applies confidence handling before publishing Fan Rank because small audiences can make a raw ratio unstable. The exact confidence implementation is kept in the app and backend code rather than reduced to a misleading one-line formula.
