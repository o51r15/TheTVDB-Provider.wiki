# tvdb-provider

A Plex metadata provider for TheTVDB: shows in every TheTVDB episode order, including the DVD and absolute orders Plex lost along with TheTVDB on 3 December 2026, and from 1.4.0 movies.

The [README](https://github.com/o51r15/TheTVDB-Provider) is the quick start. These pages are the reference.

- [Installation](Installation): Docker, Unraid, Windows, running from source, image tags
- [Configuration](Configuration): every setting, its default and why it's there
- [Episode Ordering](Episode-Ordering): how orders get from TheTVDB into Plex's Episode ordering menu. Start here if you came for DVD or absolute order
- [Movies](Movies): the second provider at `/tvdb/movies`
- [Matching](Matching): ids, title searches, scores, and why an item matched what it did
- [Fix Match fallback](Fix-Match-Fallback): TMDB and Plex's own metadata for titles TheTVDB doesn't have
- [Upgrading](Upgrading): what each release needs from you
- [Troubleshooting](Troubleshooting): start here when nothing matches
- [Endpoints](Endpoints): the HTTP side, with real sample output
- [Plex Provider API Notes](Plex-Provider-API-Notes): Plex behaviour that isn't documented, mostly found by having things break

## What it does

For shows, there's one provider at `/tvdb`. Each show tells Plex which TheTVDB episode orders it has (aired, DVD, absolute, alternate, regional, alternate DVD and alternate 2, whichever it has), and Plex lists them under the show's Edit, Advanced, Episode ordering. You pick the order per show, as you did with Plex's built-in TheTVDB agent. Season types and artwork types come from TheTVDB's live lists, and season posters follow the order you picked.

For movies, a second provider at `/tvdb/movies` serves TheTVDB's movie records. It's separate because Plex only accepts a secondary provider whose types fit the primary's. See [Movies](Movies).

Each library gets its own language and age-rating country from its Plex settings, so one provider can serve a German library and an English one. Anything TheTVDB hasn't translated falls back to English before the original language. Posters are ranked by the library's language, then TheTVDB's community score, with textless art before a wrong-language poster.

People come sorted by job: cast with their characters, then directors, writers and producers, and each episode's guest stars, director and writers. Cast photos can be the character image or the actor's own (`TVDB_CAST_IMAGE_TYPE`). Shows get their logo and square art from TheTVDB, and with a free fanart.tv key, fanart.tv's posters, backgrounds, logos, square art and season posters too.

Every show and movie carries its IMDb, TMDB and TheTVDB ids, and every episode its TheTVDB and IMDb ids, so Seerr, Kometa, Tautulli and similar tools can tell what it is. A library switched from Plex's built-in TheTVDB agent keeps each show on the same series, because Plex passes the old id along. `{tvdb-…}`, `{imdb-tt…}` and `{tmdb-…}` in a folder name pin a title that keeps matching wrong.

Automatic matches only take a sure result, so a guess never becomes a wrong match by itself. When TheTVDB doesn't have a title at all, Fix Match can offer TMDB's or Plex's results instead. See [Fix Match fallback](Fix-Match-Fallback).

Caching is tiered (an hour for most things, a day for episode lists, a week for reference data) and can be kept in a file across restarts. When TheTVDB is down or your key fails, Plex gets a 503 rather than an empty answer, which Plex would trust permanently. `/tvdb/selftest` walks through login, search and episodes and says which step broke.

It runs in Docker on x86-64 and ARM64, on Unraid from Community Applications, or as a single Windows exe. See [Installation](Installation).
