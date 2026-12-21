# Movies

From 1.4.0 the provider also serves movies, from TheTVDB's movie records, as a second provider on the same server and port.

| | Shows | Movies |
|---|---|---|
| Address | `http://<host>:8081/tvdb` | `http://<host>:8081/tvdb/movies` |
| Identifier | `tv.plex.agents.custom.tvdb` | `tv.plex.agents.custom.tvdb.movies` |
| Name in Plex | TheTVDB | TheTVDB Movies |

## Setting it up

1. Settings, Metadata Agents, Add Provider: `http://<host>:8081/tvdb/movies`
2. Add Agent for movies, with TheTVDB Movies as Primary
3. Pick that agent in a movie library's Advanced settings, then Refresh Metadata

It can also be a secondary under Plex Movie, to fill in what Plex Movie lacks.

## Why it's a separate provider

Plex only accepts a secondary provider whose types fit the primary's. When one provider served shows and movies together, Plex refused it as a secondary under Plex Movie and under Plex Series, with "The secondary provider's metadata types are not compatible with the primary provider in the group." Split in two, each is accepted.

## What a movie gets

Title, original title, summary, release date and year, runtime, studio, genres, countries, collections, the library country's age rating, cast with photos, directors, writers and producers, posters, backgrounds, logos and square art, fanart.tv's art with a key (found by the film's TMDB or IMDb id), and IMDb, TMDB and TheTVDB ids. The library's language is used as it is for shows.

## Matching

Movies match the same way shows do, described on [Matching](Matching): an id first, then the title. `{tvdb-…}`, `{imdb-tt…}` and `{tmdb-…}` in a folder or file name work, and an IMDb or TMDB id only counts when TheTVDB has it as a movie. With no title, the folder's `Name (Year)` or the release file name is used. Tested against 210 films that Plex Movie had matched: 197 matched the same film and none matched a different one. The other 13 were films TheTVDB doesn't have, or has with a year two or more off, and they stayed unmatched. For those, see [Fix Match fallback](Fix-Match-Fallback).

## Settings

| Variable | Default | What it does |
|---|---|---|
| `TVDB_MOVIES` | `true` | `false` serves shows only |
| `TVDB_MOVIES_IDENTIFIER` | `tv.plex.agents.custom.tvdb.movies` | The movie provider's identifier. Changing it means every movie matches again |
| `TVDB_MOVIES_TITLE` | `TheTVDB Movies` | Its name in Plex |
