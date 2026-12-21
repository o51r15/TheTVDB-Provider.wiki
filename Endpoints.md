# Endpoints

The service listens on **8081**. Everything Plex uses is under `/tvdb`. The
operator endpoints are at the top level.

Sample output on this page is copied from a running instance.

## Operator endpoints

### `GET /health`

Whether the service is up, plus the cache counters. There are no credentials
in it, only whether each one is set, so it's safe to paste into an issue.

```json
{
  "apiKeyConfigured": true,
  "cache": {
    "coalesced": 0,
    "entries": 10,
    "episodeTtl": 86400,
    "evictions": 0,
    "file": {
      "enabled": false
    },
    "hitRate": 0.355,
    "hits": 11,
    "maxEntries": 2000,
    "misses": 20,
    "negativeHits": 0,
    "negativeTtl": 300,
    "staticTtl": 604800,
    "ttl": 3600,
    "upstreamCalls": 10,
    "upstreamErrors": 0
  },
  "fallback": ["tmdb", "plex"],
  "languageOverride": null,
  "movies": {
    "identifier": "tv.plex.agents.custom.tvdb.movies",
    "path": "/tvdb/movies",
    "title": "TheTVDB Movies"
  },
  "orderFallback": true,
  "pinConfigured": false,
  "plexFallback": true,
  "provider": {
    "identifier": "tv.plex.agents.custom.tvdb",
    "path": "/tvdb",
    "title": "TheTVDB",
    "version": "1.4.0"
  },
  "selftest": "/tvdb/selftest?q=<show>",
  "status": "ok"
}
```

`upstreamCalls` is the number to watch. Once the cache is warm it should sit
well below the number of requests Plex makes. Right after a restart the cache
is empty, so the first scan shows a low hit rate and lots of calls. Judge it
after it's been running a while. With the cache file on, a restart doesn't
empty it, and `upstreamCalls` stays low from the start.

`fallback` lists the [Fix Match fallback](Fix-Match-Fallback) sources in
use, in order; a source without its key isn't listed. `movies` is the movie
provider, absent with `TVDB_MOVIES=false`. Both from 1.4.0. With fanart.tv
on there's also a `fanart` block with the same counters as `cache`.

`coalesced` counts requests that waited for an identical request already in
flight instead of making their own call.

`cache.file` is the optional cache file (`TVDB_CACHE_FILE`, from 1.3.2).
Without the setting it's `{"enabled": false}`, as above. With it, it looks
like this, here just after a restart, with 15 shows already in the file:

```json
"file": {
  "bytes": 3985488,
  "diskHits": 170,
  "enabled": true,
  "entries": 174,
  "maxBytes": 524288000,
  "path": "/data/cache.db",
  "writes": 0
}
```

`entries` and `bytes` are what's in the file and `maxBytes` its cap.
`diskHits` counts answers the file gave since the provider started, and
`writes` what was added since then. The memory counters above (`entries`,
`hits`, `upstreamCalls`) are for the memory cache only. If the file couldn't
be used, `enabled` is false and `error` says why.

### `GET /orders`

TheTVDB's season types, read live:

```json
{
  "seasonTypes": [
    {
      "id": 1,
      "name": "Aired Order",
      "type": "official"
    },
    {
      "id": 2,
      "name": "DVD Order",
      "type": "dvd"
    },
    {
      "id": 3,
      "name": "Absolute Order",
      "type": "absolute"
    },
    {
      "id": 4,
      "name": "Alternate Order",
      "type": "alternate"
    },
    {
      "id": 5,
      "name": "Regional Order",
      "type": "regional"
    },
    {
      "id": 6,
      "name": "Alternate DVD Order",
      "type": "altdvd"
    },
    {
      "id": 7,
      "name": "Alternate Order 2",
      "type": "alttwo"
    }
  ],
  "status": "ok"
}
```

It's an authenticated call that needs no series id, so if it answers, your
key and PIN work.

### `GET /tvdb/selftest?q=<show>`

Walks the whole chain for one show: login, season types, search, the series
record, its aired-order episodes, and the documents Plex would get. If
something's broken it tells you which step. `q` defaults to a known series if
you leave it off.

```json
{
  "apiKeyConfigured": true,
  "identifier": "tv.plex.agents.custom.tvdb",
  "order": "official",
  "pinConfigured": false,
  "query": "Firefly",
  "status": "ok",
  "steps": {
    "episodes": {
      "count": 20,
      "orderServed": "official",
      "seasons": {
        "0": 6,
        "1": 14
      }
    },
    "login": "ok",
    "mapped": {
      "firstEpisode": {
        "absoluteIndex": 15,
        "index": 1,
        "parentIndex": 0,
        "ratingKey": "ep-415679",
        "title": "Serenity"
      },
      "missingFields": [],
      "show": {
        "ratingKey": "show-78874",
        "seasons": 2,
        "title": "Firefly",
        "year": 2002
      }
    },
    "search": {
      "name": "Firefly",
      "resultCount": 6,
      "seriesId": "78874"
    },
    "seasonTypes": [
      "official",
      "dvd",
      "absolute",
      "alternate",
      "regional",
      "altdvd",
      "alttwo"
    ],
    "series": "ok"
  }
}
```

Run this first after changing anything. `missingFields` lists any mapped field
that came back empty, which is how you tell a gap in TheTVDB's data from a bug
here.

## Plex-facing endpoints

### `GET /tvdb`

The manifest, a `MediaProvider` document. Plex fetches it when you add the URL
under **Settings → Metadata Agents → Add Provider**.

```json
{
  "MediaProvider": {
    "Feature": [
      {
        "key": "/library/metadata",
        "type": "metadata"
      },
      {
        "key": "/library/metadata/matches",
        "type": "match"
      }
    ],
    "Types": [
      {
        "Scheme": [
          {
            "scheme": "tv.plex.agents.custom.tvdb"
          }
        ],
        "type": 2
      },
      {
        "Scheme": [
          {
            "scheme": "tv.plex.agents.custom.tvdb"
          }
        ],
        "type": 3
      },
      {
        "Scheme": [
          {
            "scheme": "tv.plex.agents.custom.tvdb"
          }
        ],
        "type": 4
      }
    ],
    "identifier": "tv.plex.agents.custom.tvdb",
    "title": "TheTVDB",
    "version": "1.4.0"
  }
}
```

Plex's provider API only has two features, `match` and `metadata`. Episode
orders don't need a feature of their own. They're part of the show document,
see below.

Both `/tvdb` and `/tvdb/` answer.

### `GET /tvdb/movies`

The movie provider's manifest, from 1.4.0. Everything below works the same
under `/tvdb/movies` as under `/tvdb`, for movies.

```json
{
  "MediaProvider": {
    "Feature": [
      {"key": "/library/metadata", "type": "metadata"},
      {"key": "/library/metadata/matches", "type": "match"}
    ],
    "Types": [
      {"Scheme": [{"scheme": "tv.plex.agents.custom.tvdb.movies"}], "type": 1}
    ],
    "identifier": "tv.plex.agents.custom.tvdb.movies",
    "title": "TheTVDB Movies",
    "version": "1.4.0"
  }
}
```

Each provider only answers its own types and keys: a movie key asked for
under `/tvdb`, or a show key under `/tvdb/movies`, is a 404. See
[Movies](Movies) for why there are two.

### `POST /tvdb/library/metadata/matches`

Match candidates. Plex posts hints: a title, a filename, sometimes a year,
sometimes a GUID. The provider looks for an id first: a GUID from the
library's previous agent (`com.plexapp.agents.thetvdb://78874`, `tvdb://`,
`imdb://`, `tmdb://`), then an id hint in the name (`{tvdb-78874}`,
`{imdb-tt0303461}`, `{tmdb-1437}`). It only searches by title if there isn't
one, and the candidates come back in the library's language. Automatic
matches get only sure results (82 or more); Fix Match, which Plex sends with
`manual=1`, gets everything, and from 1.4.0 can add TMDB's and Plex's results.
See [Matching](Matching) and [Fix Match fallback](Fix-Match-Fallback).

Plex matches the **show**, then asks for its seasons with
`includeChildren=1`. It doesn't send episode matches.

### `GET /tvdb/library/metadata/<ratingKey>`

One item. For a show, the response includes a `SeasonType` list of the orders
that show has. For Firefly:

```json
"SeasonType": [
  {"id": "tvdbAiring",   "source": "tvdb", "tag": "Aired",    "title": "TheTVDB (Aired Order)"},
  {"id": "tvdbDvd",      "source": "tvdb", "tag": "DVD",      "title": "TheTVDB (DVD Order)"},
  {"id": "tvdbAbsolute", "source": "tvdb", "tag": "Absolute", "title": "TheTVDB (Absolute Order)"}
]
```

When a show is set to one of those orders, Plex adds `episodeOrder` to the
show request. This is a real request from Plex 1.43.5:

```
GET /tvdb/library/metadata/show-78874?episodeOrder=tvdbDvd&includeChildren=1&updating=1&X-Plex-Country=US&X-Plex-Language=en-US&X-Plex-Text-Format=markdown
```

Plain TheTVDB names (`dvd`, `absolute`) are accepted as well as Plex's
`tvdbDvd` form. Asking for an order the show doesn't have returns no
seasons, which is what Plex's documentation asks for.

Keys:

| Key | Type |
|---|---|
| `show-78874` | show |
| `season-78874-dvd-1` | season 1, in DVD order |
| `ep-297999-dvd` | an episode, numbered for DVD order |
| `movie-12345` | a TheTVDB movie, under `/tvdb/movies` |
| `tmdbm-603` | a TMDB movie, from the Fix Match fallback |
| `tmdbs-1396`, `tmdbs-1396-s1`, `tmdbs-1396-s1-e1` | a TMDB show, season and episode |
| `plex-5d9c08…` | an item on Plex's own metadata, from the Fix Match fallback |

Plex fetches seasons and episodes by key without saying which order it wants,
so the order has to be in the key. 1.0.0's keys (`season-78874-1`,
`ep-297999`) still work and are served in aired order.

Anything that doesn't parse gets a 404 rather than a guess: `season-78874`
with no number, `season--3`, `ep-`, and so on.

GUIDs are `<identifier>://<type>/<ratingKey>`, for example
`tv.plex.agents.custom.tvdb://show/show-78874`.

That single `guid` is the provider's own name for the item. From 1.3.2 a show
also has a `Guid` list (capital G) of its ids on other sites, which is what
Seerr and similar tools read:

```json
"guid": "tv.plex.agents.custom.tvdb://show/show-78874",
"Guid": [
  {"id": "imdb://tt0303461"},
  {"id": "tmdb://1437"},
  {"id": "tvdb://78874"}
]
```

It's on a show's details and on its match results, not on seasons or
episodes. Each entry can be turned off, see
[Configuration](Configuration#metadata-shaping).

### `GET /tvdb/library/metadata/<ratingKey>/children`

Seasons of a show, or episodes of a season. For a show, `episodeOrder` picks
the order. For a season, the order comes from its key. Paged, see below.

### `GET /tvdb/library/metadata/<ratingKey>/grandchildren`

All of a show's episodes across seasons. Also paged, and also takes
`episodeOrder`.

### `GET /tvdb/library/metadata/<ratingKey>/extras`

Always an empty container. TheTVDB has no trailers, and leaving the route out
makes Plex log 404s.

### `GET /tvdb/library/metadata/<ratingKey>/images`

Artwork for a show, season, episode or movie. When TheTVDB can't be reached
it answers 503, not an empty list, from 1.4.0. Plex asks for this even though it isn't
in the manifest. Without it, Plex retried a 404 eight times per show in the
logs that led to adding it.

It's also what Plex reads when you open **Edit → Poster / Background /
Logo / Square Art**, so everything there comes from this list. A show gets
TheTVDB's posters, backgrounds, ClearLogo (Logo) and icon (Square Art). A
season gets that season's own posters for the order in its key (from 1.3.0;
before that it got the whole show's art). With `FANART_API_KEY` set,
fanart.tv's art follows TheTVDB's, and an aired-order season gets fanart.tv's
season posters too. See
[Configuration](Configuration#fanarttv-artwork-optional). From 1.3.1 a
season's details carry the same posters, and an episode's still is a `snapshot`
here as in its details (it was a `coverPoster`).

## Paging

Plex sends paging as the `X-Plex-Container-Start` and `X-Plex-Container-Size`
query parameters on GETs, and sometimes as headers with the same names. Query
parameters are read first.

```
GET /tvdb/library/metadata/show-78874/extras?X-Plex-Container-Size=50&X-Plex-Container-Start=0
```

Every container reports `totalSize` along with `size` and `offset`, so Plex
knows when to stop.

## Container shape

Two rules that fail silently if you get them wrong:

- A nested container is an **object**, never a bare array:
  `{"size": 3, "Metadata": [...]}`.
- Plex treats an empty `200` as the truth ("this show has no episodes"), and
  the `local://` stubs it then creates are permanent. So when TheTVDB can't be
  reached, the answer has to be a **5xx or 404**, never an empty success. The
  provider answers `503` for exactly this reason.

More in [Plex Provider API Notes](Plex-Provider-API-Notes).
