# Home

Aeon is an open-source manhwa catalogue and feed viewer. This guide explains the app without requiring a separate introduction page.

## Screens

<table>
<tr>
<td><img src="https://github.com/zerodox9000-eng/Manhwa_pwa/wiki/assets/home.png" alt="Home feed" width="220"></td>
<td><img src="https://github.com/zerodox9000-eng/Manhwa_pwa/wiki/assets/feeds.png" alt="Feeds page" width="220"></td>
</tr>
<tr>
<td align="center">Home</td>
<td align="center">Feeds</td>
</tr>
<tr>
<td><img src="https://github.com/zerodox9000-eng/Manhwa_pwa/wiki/assets/details.png" alt="Title details page" width="220"></td>
<td><img src="https://github.com/zerodox9000-eng/Manhwa_pwa/wiki/assets/settings.png" alt="Settings page" width="220"></td>
</tr>
<tr>
<td align="center">Title details</td>
<td align="center">Settings</td>
</tr>
<tr>
<td><img src="https://github.com/zerodox9000-eng/Manhwa_pwa/wiki/assets/first-load.png" alt="First library load" width="220"></td>
<td></td>
</tr>
<tr>
<td align="center">First library load</td>
<td></td>
</tr>
</table>

## Pages

- [Home](Home): feed order, swiping, position memory, and shortcuts.
- [Feeds](Feeds): LIST, MY LIST, segments, feed creation, sharing, and exports.
- [Logic Feed Settings](Logic-Feed-Settings): filters, sorting, statistics, and display options.
- [MY LIST](My-List): custom title lists, ordering, adding, removing, and rearranging.
- [Search](Search): title, alias, creator, partial, and jumbled-word search.
- [Title Details](Title-Details): title information, descriptions, tags, links, and actions.
- [Settings](Settings): appearance, library refresh, session restoration, and backups.
- [Sharing and Backups](Sharing-and-Backups): links, JSON files, imports, and exports.
- [Fan Rank](Fan-Rank): calculation, catalogue distribution, and examples.
- [Sensitive Content](Sensitive-Content): optional BL, GL, Yaoi, Yuri, and SMUT/EROTICA settings.
- [Project and License](Project-and-License): source repository, creator link, and MIT license.

## Feed swiping

Swipe left or right across the feed area to move between Home feeds. Each feed is a separate page. Vertical scrolling inside a feed is independent from horizontal feed movement.

The feed order is the order shown in Feeds. Segments appear in their order, followed by the feeds inside each segment. A feed hidden from Home remains available in Feeds.

## Segment visibility

Use the eye control on a segment in Feeds to decide whether its feeds are included on Home. Hiding a segment does not delete the segment or its feeds.

## Feed position memory

Aeon remembers the vertical position for a feed. Opening a title and going back returns to that feed position when the browser still has the saved session state.

If a feed has never been opened, it starts at the top. Changing the grid columns can change the row layout, so the app may use the nearest safe position after a grid change.

## Home shortcuts

- Double-tap **Home** in the bottom navigation to return to the first visible Home feed at its top.
- On Home, double-tap a feed title to open that feed's settings.
- Double-tap the surrounding feed header card to search titles already inside that feed.

The title shortcut and the header-card shortcut are separate. Tapping a cover opens its title details.

## Inline feed search

The header-card shortcut adds a search field below the feed header. Results stay inside the current feed and keep their original feed rank number. Clear the field to show the full feed again.

---

## Guide navigation

[Home](Home) | [Feeds](Feeds) | [Logic Feed Settings](Logic-Feed-Settings) | [MY LIST](My-List) | [Search](Search) | [Title Details](Title-Details) | [Settings](Settings) | [Sharing and Backups](Sharing-and-Backups) | [Fan Rank](Fan-Rank) | [Sensitive Content](Sensitive-Content) | [Project and License](Project-and-License)
