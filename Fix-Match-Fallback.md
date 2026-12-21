# Fix Match fallback

From 1.4.0, Fix Match can list results from TMDB, or from Plex's own metadata, for titles TheTVDB doesn't have. This page explains why it exists, what we're unsure of, and how it works.

## Why it exists

It was built out of frustration. A Plex agent matches through its primary provider, and in our testing nothing else can step in when that provider doesn't have a title. With this provider as primary, a show or film missing from TheTVDB simply couldn't be matched: there was no way to give it metadata short of moving it to a library with another agent. We wanted this provider to be a full working alternative for what most people need, so we added a way out for those few titles. It's meant for emergencies only. It never acts on its own, and it stays out of the way whenever TheTVDB has the title.

What Plex has said that led us here:

- In Plex's [announcement thread](https://forums.plex.tv/t/announcement-custom-metadata-providers/934384?page=2) (page 2, 15 December 2025), the developer who posted Plex's announcement says the primary provider is the one that "will be used for matching", and describes match requests going to the primary provider.
- In a [July 2026 thread](https://forums.plex.tv/t/custom-metadata-agent-with-nfo-and-plex-movie-fallback/940951) asking for exactly this kind of fallback, the same developer answered: "The primary provider you use is the one that provides the match." The other providers only add metadata after that.
- Plex's [API reference](https://developer.plex.tv/pms/) lets Fix Match search another agent, but applying a result sends Plex only its guid, name and year.

What we saw ourselves, on Plex Media Server 1.43.6 in December 2026:

- In a library on this provider with no secondary, picking Plex Movie's result for Yellow Mirror in Fix Match stored Plex's guid and the title, then Plex sent the next request to this provider anyway. No summary, cast or genres arrived.
- In a movie agent with this provider as primary and Plex Movie as secondary, Fix Match listed only this provider's results. It never searched Plex Movie. The secondary only filled in fields once the primary had matched.

## We could be wrong

All we claim is that our testing, and what we've found Plex saying, show no other way to match a title the primary provider lacks. We found no Plex statement that rules one out either. If you know a supported way, a setting, an agent layout or a Fix Match option we missed, please [open an issue](https://github.com/o51r15/TheTVDB-Provider/issues). We'd happily retire this in favour of it.

## How it works

It only takes part in Fix Match (Plex marks those requests `manual=1`), and only when TheTVDB has no sure result, one scoring 82 or more. Automatic matches never use it. When TheTVDB has the title, Fix Match looks the same as without it.

Results are labelled `[From TMDB]` or `[From Plex]`. The first source's best result scores 81 and the second's 80, with guesses from each at 40 and below, so TheTVDB's own results are never pushed down by them. A title already in TheTVDB's list is left out, and a title both sources have is listed once, from the first.

An example: Fix Match for Abby's with the wrong year (2025) lists TheTVDB's Abby's first at 60. TMDB's Abby's is left out because it's the same show. Mister Sleep, a 2024 film TheTVDB doesn't have, comes back from TMDB at 81 with nothing sure from TheTVDB above it.

## The two sources

| | TMDB | Plex |
|---|---|---|
| Needs | `TMDB_API_KEY`: a free v3 API key or v4 read access token from [TMDB](https://www.themoviedb.org/settings/api) | `PLEX_TOKEN`: your Plex account's token |
| Movies get | Title, original title, summary, tagline, year, runtime, studio, genres, countries, collection, the library country's rating, cast and crew with photos, posters, backgrounds and logos, plus fanart.tv's | Plex's own record for it |
| Shows get | The show, every season including specials, every episode with directors, writers and guest stars, artwork, plus fanart.tv's | Plex's own record for it |
| Episode orders | Aired order only | Plex's |
| Ids | IMDb, TMDB and TheTVDB where TMDB has them | Plex's |
| To keep in mind | TMDB asks for attribution; the README carries it | It uses Plex's metadata service with your token, and Plex could stop that at any time. Anyone who can reach the provider's port fetches Plex's metadata on your account, so keep it on your LAN |

The TMDB key is sent as a header for a read access token or as a query parameter for a v3 key, and never logged. Plex's token is sent as a header, never in a URL, and never logged.

## Settings

| Variable | Default | What it does |
|---|---|---|
| `TVDB_FALLBACK` | `tmdb,plex` | The sources Fix Match uses, in order: `tmdb,plex`, `plex,tmdb`, `tmdb`, `plex` or `off` |
| `TMDB_API_KEY` | | TMDB's key. Without it, TMDB is skipped |
| `PLEX_TOKEN` | | Your Plex token. Without it, Plex is skipped |
| `TVDB_PLEX_FALLBACK` | `true` | `false` stops Plex's results being offered while the token stays set |

The first source fills Fix Match first. A source without its key is skipped, so with only `TMDB_API_KEY` set the default order means TMDB alone. `/health` lists the sources in use under `fallback`.

## Living with it

An item matched to TMDB or Plex stays on that source: on a refresh it's matched to the same entry again as long as it still fits. To move it back to TheTVDB, use Fix Match and pick TheTVDB's result.

Turning a source off stops it being offered. Items already matched to TMDB keep being served while the key is set. Items matched to Plex need the token: without it they answer 503, and Plex keeps what it already has and tries again later.

## Tested

On Plex Media Server 1.43.6, December 2026:

- Yellow Mirror (2026), a film TheTVDB doesn't have, matched to TMDB in a movie library. Plex stored the summary, PG rating, studio, genres, IMDb and TMDB ids, 13 cast members with photos, the director, and offers 11 posters and 10 backgrounds. All of it stayed through a forced refresh.
- Abby's (2019) matched to TMDB in a TV library to try the show side: the show, its season, all 10 episodes with titles and stills, and episode 1's director, writer and guest stars, all kept through a forced refresh. It went back to TheTVDB with Fix Match afterwards.
