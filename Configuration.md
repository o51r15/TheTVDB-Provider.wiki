# Configuration

Everything is environment variables. The Plex provider API has no Plex-side
preferences UI, so there is nowhere else for settings to live.

`.env.example` in the repo carries the same list with comments.

## Credentials

| Variable | Default | What it does |
|---|---|---|
| `TVDB_API_KEY` | | **Required.** A v4 key from [thetvdb.com/api-information](https://www.thetvdb.com/api-information) |
| `TVDB_PIN` | | Your subscriber PIN, paired with the project key |

TheTVDB v4 keys are issued **per project, not per user**: *"v4 API keys are
now per-project, and not for use by individual users."* Two models exist: a
negotiated commercial licence, or a user-supported key where each end user
holds their own subscription PIN.

So whether you need `TVDB_PIN` depends on your key. A licensed key works
without one; a user-supported key fails `/login` without it. The provider
tries the credentials at startup and says which case you are in:

```
INFO  TheTVDB credentials accepted (PIN not needed)
ERROR TheTVDB rejected the API key and no TVDB_PIN is set - a
      user-supported project key needs each subscriber PIN
```

If your key requires payment you are invoiced, and an unpaid key **expires
after 7 days**, which shows up as that same startup error rather than a
quiet failure mid-scan.

A v4 key looks like `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`. Since 1.2.0 a key
pasted without its dashes, or with quotes or spaces around it, is put back in
that form, and the log says so. A key in any other shape, such as an old
16-character v3 key, is named as the problem when TheTVDB refuses it.

Neither value is ever logged, echoed in a response, or written to disk.
`/health` reports only whether each is set.

## Ordering

| Variable | Default | What it does |
|---|---|---|
| `TVDB_ORDER_FALLBACK` | `true` | If a show has no aired-order episodes, serve TheTVDB's default order for it instead of nothing |
| `TVDB_FULL_ORDERS_ONLY` | `false` | `true` only lists an order if it has every released episode |

TheTVDB sometimes has an order that stops short of the show. By default those
are still offered, and if you pick one, the episodes it's missing come up
without metadata. Turn `TVDB_FULL_ORDERS_ONLY` on to hide them. Specials and
episodes that haven't aired yet don't count, so a show that's still airing
keeps an order that's complete up to now.

Plex stores each show's list of orders, so a change to this setting shows up
in a show's menu only after a **Refresh Metadata** on that show.

The order itself isn't configured here. It's picked per show in Plex, under
**Edit → Advanced → Episode ordering**. See [Episode Ordering](Episode-Ordering).

1.0.0 had `TVDB_ORDER_PROVIDERS` and `TVDB_ORDER_OVERRIDES`. Both were removed
in 1.0.1 and are ignored if they're still set.

## Language

| Variable | Default | What it does |
|---|---|---|
| `TVDB_LANGUAGE` | | Unset: each library's own language. Set: that language for every library. A TheTVDB code (`eng`, `deu`, `pt` for Brazilian, `por` for Portugal) |
| `TVDB_LANGUAGE_FALLBACKS` | `eng` | Tried in order when the library's language has no translation |
| `TVDB_ARTWORK_LANGUAGE_FILTER` | `true` | Drop artwork in an unwanted language |

Plex sends every request with the library's language and certification
country (`X-Plex-Language: de-DE`, `X-Plex-Country: DE`). The language is
the library's **General** setting in Plex, and the country is **Advanced →
Certification country**. So with `TVDB_LANGUAGE` unset, a German library and
an English one can use the same provider and each gets its own language.
Setting `TVDB_LANGUAGE` overrides that for every library. It has no effect on
the country.

Before 1.1.0, `TVDB_LANGUAGE` defaulted to `eng` and was the only way to pick
a language. If you set it for that reason, remove it and let Plex decide.

Plex sends two-letter codes and TheTVDB uses three-letter ones. The
conversion follows the ISO standards, with TheTVDB's regional entries
handled first: `pt-BR` is Brazilian Portuguese (`pt`) and plain `pt` is
Portugal's (`por`), `zh-TW` is `zhtw`, `zh-HK` is Cantonese (`yue`) and `zh`
is `zho`. Norwegian `nb` and `nn` both go to `nor`. A language Plex sends
that TheTVDB doesn't have falls back to English.

Titles, summaries and episode names are taken one field at a time: the
library's language, then `TVDB_LANGUAGE_FALLBACKS`, then the base record,
which TheTVDB keeps in the show's original language. Without the fallback an
untranslated Japanese show would read in romaji.

The exception is a library set to the show's own language. A Japanese
library on an anime gets the base record's Japanese, not the English
fallback. (Before 1.1.1, season episode lists got this wrong and showed
English.)

Age ratings use the country. TheTVDB lists one rating per country, and the
provider sends the one for the library's certification country. From 1.4.0
that's the only one: a show with no rating for that country gets none,
where earlier releases fell back to the show's own country, then the US. Non-US ratings go to Plex with a country
prefix (`gb/18`), and Plex shows just the `18`.

The artwork filter is not absolute: posters are ranked by language, then by
TheTVDB community score, with textless art ranked above a wrong-language
poster. If filtering would leave an image type with nothing at all, the best
available is kept anyway, so a show with only Japanese posters still gets a
poster.

## Matching

| Variable | Default | What it does |
|---|---|---|
| `TVDB_MATCH_BY_ID_HINT` | `true` | Honour `{tvdb-…}`, `{imdb-tt…}` and `{tmdb-…}` in folder and file names |
| `TVDB_MATCH_BY_FILENAME` | `true` | Fall back to the filename when no title hint arrives |
| `TVDB_STRIP_PATH` | `true` | Use only the last path segment of a filename hint |
| `TVDB_MAX_RESULTS` | `20` | Automatic-match candidate cap |
| `TVDB_MAX_PAGE_SIZE` | `500` | Ceiling on a children page |
| `TVDB_MAX_EPISODE_PAGES` | `40` | Guard against a pathological series paging forever |

How the search and the scores work is on [Matching](Matching). Automatic matches only take results scoring 82 or more; Fix Match shows everything.

A provider cannot influence Plex's scanner at all, so an id hint in the
folder name is the only reliable way to pin a show that keeps matching
wrong. `{imdb-…}` and `{tmdb-…}` resolve through `/search/remoteid`, which
covers Sonarr-managed folders that carry no TheTVDB id.

The same setting covers ids Plex passes on from a library's previous agent.
When a library is switched from Plex's built-in TheTVDB agent, each match
request carries that agent's id (`com.plexapp.agents.thetvdb://78874?lang=en`)
and the show is matched on it without a title search. `tvdb://`, HAMA's
`tvdb-` ids and IMDb and TMDB ids are read too. IMDb and TMDB ids are looked
up on TheTVDB and only a TV series counts for a show, and only a movie for a
film, because TMDB uses the same numbers for shows and movies.

An id left on an item by an earlier match must fit it (the year within one,
or the name when there's no year) before it's used. Plex keeps an item's ids
even after it's unmatched. Ids in folder and file names are always used.

## Fix Match fallback

| Variable | Default | What it does |
|---|---|---|
| `TVDB_FALLBACK` | `tmdb,plex` | Fix Match sources for titles TheTVDB lacks, in order: `tmdb,plex`, `plex,tmdb`, `tmdb`, `plex` or `off`. From 1.4.0 |
| `TMDB_API_KEY` | | TMDB's free v3 API key or v4 read access token. Without it TMDB is skipped. From 1.4.0 |
| `PLEX_TOKEN` | | Your Plex account token, for Plex's own metadata. Without it Plex is skipped. From 1.4.0 |
| `TVDB_PLEX_FALLBACK` | `true` | `false` stops Plex's results being offered with the token still set. From 1.4.0 |
| `TMDB_API_BASE` | `https://api.themoviedb.org/3` | |
| `PLEX_METADATA_BASE` | `https://metadata.provider.plex.tv` | |

These only ever add results to Fix Match, and only when TheTVDB has no sure
result. Automatic matches never use them. The first source's results list
first, and a title both have is listed once, from the first. Neither key is
logged; `/health` lists the sources in use under `fallback`. Why this exists,
and what we may have wrong about Plex, is on
[Fix Match fallback](Fix-Match-Fallback).

The Plex token is your account's credential. Anyone who can reach the
provider's port can fetch Plex's metadata on your account through it, so keep
the port on your LAN. The same token is what `tools/rematch_unmatched.py`
reads.

## Movies

| Variable | Default | What it does |
|---|---|---|
| `TVDB_MOVIES` | `true` | Serve movies as a second provider at `/tvdb/movies`. `false` serves shows only. From 1.4.0 |
| `TVDB_MOVIES_IDENTIFIER` | `tv.plex.agents.custom.tvdb.movies` | The movie provider's identifier |
| `TVDB_MOVIES_TITLE` | `TheTVDB Movies` | Its name in Plex |

See [Movies](Movies) for setting it up and why it's a separate provider.

## Metadata shaping

| Variable | Default | What it does |
|---|---|---|
| `TVDB_INCLUDE_CAST` | `true` | Send the cast (actors and guest stars) |
| `TVDB_INCLUDE_CREW` | `true` | Send directors, writers and producers |
| `TVDB_MAX_CAST` | `40` | Cap on cast entries. Crew isn't capped |
| `TVDB_EPISODE_PEOPLE` | `true` | Episode guest stars, directors, writers and IMDb ids. From 1.3.0; on by default from 1.4.0 |
| `TVDB_THEME_MUSIC` | `false` | Theme song from Plex's theme library. From 1.3.0; off by default from 1.3.1 |
| `TVDB_CAST_IMAGE_TYPE` | `character` | Cast thumbnails: `character` or `person`. From 1.2.0 |
| `TVDB_COLLECTIONS_FROM_NETWORKS` | `false` | A collection per network |
| `TVDB_COLLECTIONS_FROM_GENRES` | `false` | A collection per genre |
| `TVDB_GUID_IMDB` | `true` | Send the IMDb id. From 1.3.2 |
| `TVDB_GUID_TMDB` | `true` | Send the TMDB id. From 1.3.2 |
| `TVDB_GUID_TVDB` | `true` | Send the TheTVDB id. From 1.3.2 |

Each show and movie carries a list of outside ids (Plex calls it `Guid`), which Seerr,
Overseerr forks, Kometa, Tautulli and Trakt tools read to tell which show it
is, and from 1.4.0 each episode carries its TheTVDB id and, with episode
people on, its IMDb id. The IMDb and TMDB ids come from TheTVDB's own links.
For a show only TheTVDB's TV link to TMDB is used, and for a movie only its
movie link, never its person or collection links, and a link that isn't a proper id is left out. A show gets them on its
next Refresh Metadata. Turn one off if TheTVDB's links to that site are
giving you wrong matches somewhere; with `TVDB_GUID_TMDB=false`, Seerr looks
the TMDB id up from the TheTVDB id itself, as it did before 1.3.2.

TheTVDB keeps two images for a cast member: the character's (`image`) and the
actor's own photo (`personImgURL`). The default sends the character image. For
anime that's a drawing of the character, so `person` sends the actor's photo
instead, which is what Plex's built-in TheTVDB agent showed. A cast member
with no photo falls back to the character image. Any value other than
`person` means `character`. Run Refresh Metadata after changing it.

Since 1.3.0 people are sorted by job. Actors and guest stars are the cast
(`Role`), with their character. Directors go under `Director`; writers and
creators under `Writer`; producers, executive producers and showrunners
under `Producer`. Before that everyone was in the cast, so a show's creator
could appear as an actor. An actor credited for two characters is listed
once, as `A / B`.

TheTVDB's episode lists carry no people, only each episode's own record
does, and Plex only ever loads episodes through their season's list. So
`TVDB_EPISODE_PEOPLE` fetches each episode's record when Plex loads the
season, eight at a time: one call per episode the first time (measured:
2.0 s for a 13-episode season, 3.2 s for 28), then served from the episode
cache. A failed lookup leaves that episode without people rather than
failing the season. It's on by default from 1.4.0; set it to `false` to save
the calls.

Theme songs come from `https://tvthemes.plexapp.com/<tvdb id>.mp3`, the
library Plex's built-in agent used. The provider checks the file exists
before sending it, and remembers the answer for `TVDB_STATIC_CACHE_TTL`.
`TVDB_THEME_BASE` changes the host.

From 1.3.1 themes are off unless `TVDB_THEME_MUSIC=true`. As of December 2026
`tvthemes.plexapp.com` answers with a Cloudflare "you have been blocked"
page, from home connections, servers and VPNs alike, so every check came
back as "no theme". Plex drops a theme the provider stops sending, so shows
lost their themes on refresh either way. Turn it back on if the library opens
up again; checking the URL above in a browser shows whether it has.

## fanart.tv artwork (optional)

| Variable | Default | What it does |
|---|---|---|
| `FANART_API_KEY` | | A fanart.tv project API key. Turns the artwork on. From 1.3.0 |
| `FANART_CLIENT_KEY` | | A fanart.tv VIP member's personal key, sent along with it |
| `FANART_LANGUAGES` | `en,00` | Art languages to prefer after the library's own. `00` is textless |
| `FANART_MAX_PER_TYPE` | `20` | Most images of each kind to send. `0` for no limit |
| `FANART_CACHE_TTL` | `86400` | Seconds to keep a show's fanart.tv record |
| `FANART_TIMEOUT` | `10` | Seconds to wait for fanart.tv |
| `FANART_API_BASE` | `https://webservice.fanart.tv/v3` | |

With a fanart.tv key (free at [fanart.tv](https://fanart.tv/)), fanart.tv's
art is added after TheTVDB's. Plex lists all of it under the show's **Edit →
Poster / Background / Logo / Square Art**, and season posters under each
season's Edit.

| fanart.tv | Plex |
|---|---|
| `tvposter` | Poster |
| `showbackground` | Background |
| `hdtvlogo`, `clearlogo` | Logo |
| `tvsquare` | Square Art |
| `seasonposter` | Season poster, aired order only |
| `seasonthumb` | Season background, aired order only |

fanart.tv finds shows by their TheTVDB id, so every show can have art there.
TheTVDB's own art stays first, so its best poster and background stay the
defaults; fanart.tv's are there to pick. Within each kind, the library's
language comes first (or `TVDB_LANGUAGE` when it's set), then
`FANART_LANGUAGES` in order, most liked first. Backgrounds put textless art
first. Art in other languages is only used when there's nothing in a wanted
one.

fanart.tv numbers seasons the way aired order does, so a season in DVD,
absolute or another order gets TheTVDB's season posters only, rather than
fanart.tv art for a different season.

Put the key here, not in a separate fanart.tv provider in the agent. Plex
builds the Edit lists from the primary provider only; an additional provider
can only fill a slot that's empty, with its first image. That's why the
Fanart.tv-Provider was retired and fanart.tv is built in.

Art is never worth failing a request over. If fanart.tv is slow or down, the
provider tries once more, then leaves fanart.tv alone for
`TVDB_NEGATIVE_CACHE_TTL` seconds and sends TheTVDB's art on its own. A
show fanart.tv has nothing for is remembered as such. The keys are never
logged or echoed; `/health` shows `fanart.enabled` and the cache counters.

## Caching

| Variable | Default | What it does |
|---|---|---|
| `TVDB_CACHE_TTL` | `3600` | General responses |
| `TVDB_EPISODE_CACHE_TTL` | `86400` | Episode lists |
| `TVDB_STATIC_CACHE_TTL` | `604800` | Reference data: season types, artwork types |
| `TVDB_NEGATIVE_CACHE_TTL` | `300` | How long a known-absent record is remembered |
| `TVDB_CACHE_MAX_ENTRIES` | `2000` | Most entries kept in memory, oldest evicted first |
| `TVDB_CACHE_FILE` | | Optional. Also keep the cache in this SQLite file. From 1.3.2 |
| `TVDB_CACHE_FILE_MAX_MB` | `500` | Size cap for that file, oldest dropped first. From 1.3.2 |

Tiered because the costs differ by orders of magnitude. An episode list for a
long-running series is dozens of paged calls and changes rarely; reference
data changes less still, and TheTVDB's own guidance is to cache it for about
a week.

Misses are cached too. Plex retries a failed image lookup hard (eight times
in a row, observed), and without remembering the absence each retry was a
fresh upstream call for a record already known to be missing. With it, eight
such lookups cost two calls.

Transport failures and 5xx are deliberately **not** cached as negative: a
blip should not make a series look absent for the next five minutes.

`/health` reports live counters: hits, misses, negative hits, hit rate,
evictions, upstream calls and coalesced requests.

### Keeping it across restarts

The cache is in memory, so a restart or an update starts it empty. With
`TVDB_CACHE_FILE` set, it's kept in a SQLite file too. The memory cache stays
in front; the file only answers what memory doesn't have, and every entry
keeps the time it was first stored, so a restart doesn't give anything a
longer life. TheTVDB's and fanart.tv's entries share the file.

In Docker, mount a folder and point the setting into it:

```yaml
    volumes:
      - ./data:/data
```

```
TVDB_CACHE_FILE=/data/cache.db
```

The container runs as uid 1000, so a host folder needs `chown 1000:1000`. A
named volume works as it is. On Windows, a plain name such as
`tvdb-cache.db` goes next to the exe.

Entries are zlib-compressed. Most of the file is TheTVDB's episode lists, and
a long anime with several orders is around a megabyte of it; 15 test shows,
three of them long anime, came to about 4 MB. When the file passes
`TVDB_CACHE_FILE_MAX_MB` the oldest entries go until it's at 90% of the cap,
and the space is handed back.

Nothing about the file can take the provider down. If it can't be opened or
written (a folder it can't write to, a full disk), the provider logs one line
saying why, shows the reason in `/health` under `cache.file.error`, and
carries on in memory. A file that isn't a database any more is moved aside
to `cache.db.bad` and started fresh. A file written by another version of
the format is started over, since it's only a cache.

## Service

| Variable | Default | What it does |
|---|---|---|
| `TVDB_API_BASE` | `https://api4.thetvdb.com/v4` | Upstream base URL |
| `TVDB_TIMEOUT` | `30` | Per-request timeout, seconds |
| `TVDB_RETRIES` | `3` | Attempts on transport failure or 5xx |
| `TVDB_TOKEN_TTL` | `2592000` | Forces a re-login before this elapses |
| `TVDB_IDENTIFIER` | `tv.plex.agents.custom.tvdb` | The provider's identifier. Changing it means every show has to match again |
| `TVDB_TITLE` | `TheTVDB` | The agent name in Plex, and the start of each order's name in the Episode ordering menu |
| `TVDB_VERSION` | `1.4.0` | Reported in the manifest |
| `TVDB_LOG_LEVEL` | `INFO` | `DEBUG` logs every request Plex sends, including the match hints and the order it asked for |

`TVDB_IDENTIFIER` must start with `tv.plex.agents.custom.` or Plex rejects the
registration.

A v4 token is long-lived, so `TVDB_TOKEN_TTL` is a backstop rather than the
mechanism: an unauthorised reply triggers exactly one re-login and retry, which
is what actually keeps the provider up. A provider trusting only a TTL would
serve 401s until the clock ran out.

## A note on int settings

These are read at import. A non-numeric value falls back to the default and
says so on stderr rather than killing the container with a bare `ValueError`
naming no variable:

```
TVDB_TIMEOUT='notanumber' is not a number; using 30
```
