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

These charts use the full catalogue export generated on **2026-07-16**. The catalogue contains 19,004 titles. The charts use every catalogue title with the relevant value available, without filtering to a safe-title subset and without adding an N/A bar. The current coverage is 13,172 titles with popularity, 9,008 with favourites, and 9,008 with both values needed for Fan%. The catalogue and these counts can change after a library update.

![Popularity distribution across the full catalogue](https://github.com/zerodox9000-eng/Manhwa_pwa/wiki/assets/popularity-distribution.svg)

*Popularity distribution by value band. The bands are widened because popularity is unevenly distributed.*

![Favourites distribution across the full catalogue](https://github.com/zerodox9000-eng/Manhwa_pwa/wiki/assets/favourites-distribution.svg)

*Favourites distribution by value band.*

![Fan% distribution across the full catalogue](https://github.com/zerodox9000-eng/Manhwa_pwa/wiki/assets/fan-percent-distribution.svg)

*Fan% distribution, where Fan% is favourites divided by popularity.*

## Examples from the current catalogue

The examples below are selected normal-catalogue entries. Each has a Fan Rank of at least 90% and a popularity percentile above 70%. They are spread across different popularity percentile bands. The charts above use the full catalogue and are not limited to these examples.

| Title | Fan Rank | Popularity percentile | Popularity | Favourites |
| --- | ---: | ---: | ---: | ---: |
| A Life for a Lie | 90% | 74% | 631 | 18 |
| I'm a Mom | 97% | 79% | 896 | 38 |
| Knife in Her Heart | 93% | 83% | 1,163 | 37 |
| Supsogui Dam | 98% | 86% | 1,494 | 69 |
| Demon King of the Royal Class | 91% | 98% | 11,526 | 323 |
| How to Win My Husband Over | 100% | 99% | 19,429 | 1,390 |
| To Drown In You | 93% | 83% | 1,126 | 36 |
| The Return of the Disaster-Class Hero | 96% | 100% | 36,749 | 1,411 |
| My Beloved Oppressor | 97% | 92% | 2,781 | 112 |
| Spirit Fingers | 100% | 96% | 5,241 | 528 |
| Juvenile Offender | 90% | 95% | 4,026 | 111 |
| Hell is Other People | 94% | 90% | 2,159 | 71 |

The values above are a snapshot. They are not permanent ratings and can move when the catalogue or AniList statistics change.

## Formula notes

The raw ratio, percentile meanings, and underrated-score relationship above are the parts exposed by the app's data and code. The app also applies confidence handling before publishing Fan Rank because small audiences can make a raw ratio unstable. The exact confidence implementation is kept in the app and backend code rather than reduced to a misleading one-line formula.

---

## Guide navigation

[Home](Home) | [Feeds](Feeds) | [Logic Feed Settings](Logic-Feed-Settings) | [MY LIST](My-List) | [Search](Search) | [Updates](Updates) | [Title Details](Title-Details) | [Settings](Settings) | [Sharing and Backups](Sharing-and-Backups) | [Fan Rank](Fan-Rank) | [Sensitive Content](Sensitive-Content) | [Project and License](Project-and-License)
