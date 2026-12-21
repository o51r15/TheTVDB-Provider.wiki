# Matching

How the provider decides which TheTVDB show or film an item is, and why Plex's Fix Match list looks the way it does. This is 1.4.0's matching; earlier releases are on [Upgrading](Upgrading).

## Ids first

A match request is tried by id before any title search, in this order:

1. The provider's own key, when the item is already matched here.
2. An id Plex passes on from the library's previous agent, such as `com.plexapp.agents.thetvdb://78874`, `tvdb://`, HAMA's `tvdb-` ids, or IMDb and TMDB ids.
3. `{tvdb-78874}`, `{imdb-tt0303461}` or `{tmdb-1437}` in the folder or file name.

IMDb and TMDB ids are looked up on TheTVDB, and only a series counts for a show and only a movie for a film, because TMDB uses the same numbers for both.

An id left on an item by an earlier match has to fit it: the year within one of the item's, or the name when there's no year. Plex keeps those ids even after an item is unmatched, and sends them with the next match, so an old wrong match could otherwise keep coming back. Ids in folder and file names are always trusted, since you put them there.

A provider can't influence Plex's scanner, so an id in the folder name is the one sure way to pin a title that keeps matching wrong.

## Then the title

When there's no usable id, the title is searched on TheTVDB, as written and then in other forms until something with that name turns up:

- with the year, then a year either side, then any year
- without a leading "The", "A" or "An", and with "&" read as "and"
- with the last one to three words dropped, for a long title TheTVDB knows by a shorter name (only whole-name matches count)
- in pieces, for long titles, where every piece has to be in the name

A year only comes from the title when it's in brackets, `Firefly (2002)`, so `1923` or `Blade Runner 2049` stay titles. A release file name gives the last year before its tags: `Blade.Runner.2049.2017.1080p` is Blade Runner 2049 from 2017. With no title at all, the folder's `Name (Year)` or the file name is used.

Entries TheTVDB still lists in search but that no longer load (merged or deleted) are skipped.

## Scores

| Score | Meaning |
|---|---|
| 100 | Matched by id, or named like the title and within a year of it (or no year asked). The first such result gets 100, the next 98, and so on down to 82 |
| 75 | Named like the title, but TheTVDB has no year for it |
| 60 | Named like the title, but the years are further apart |
| 50 and down | A guess: the name doesn't match |

"Named like the title" means its name, one of its translations or one of its aliases, compared without a leading article and with "&" as "and". Among results with the same name, one whose own name is the title, as written, comes before one that only matches through a translation or an added article: Ghost Game (2024) before The Ghost Game (2025), Prison School before Prison School (MBS).

## Automatic matches and Fix Match

Automatic matches only get sure results, 82 and up. Plex applies the top result of a custom provider at any score (we saw it take a 50), so a guess would otherwise become a wrong match without anyone choosing it. An item with no sure result stays unmatched, and Fix Match shows everything, guesses included, for you to pick from.

When TheTVDB has nothing sure, Fix Match can also offer TMDB's or Plex's results. See [Fix Match fallback](Fix-Match-Fallback).

## Seasons

Plex matches seasons separately, and a season's request sometimes carries only the show's title and year, not its TheTVDB id. Then the season is matched to a series with the show's exact name, the year decides between series with the same name, and the season is left unmatched rather than guessed when that can't be settled. [Troubleshooting](Troubleshooting#a-remake-or-ova-in-place-of-the-show) has the details and what went wrong before 1.3.1.

## Settings

`TVDB_MATCH_BY_ID_HINT`, `TVDB_MATCH_BY_FILENAME`, `TVDB_STRIP_PATH` and `TVDB_MAX_RESULTS` are on [Configuration](Configuration#matching).
