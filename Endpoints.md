# Endpoints

The service listens on **8081**. Everything Plex uses lives under a per-order
prefix; the operator endpoints sit at the root.

The sample output below is real, copied from a running instance.

## Operator endpoints

### `GET /health`

Liveness plus a live picture of the cache. No credentials in the output —
only whether each is set, so it is safe to paste into an issue.

```json
{
  "status": "ok",
  "apiKeyConfigured": true,
  "pinConfigured": false,
  "language": "eng",
  "orderFallback": true,
  "orderOverrides": {},
  "selftest": "/aired/selftest?q=<show>",
  "providers": {
    "aired": {
      "identifier": "tv.plex.agents.custom.tvdb.aired",
      "path": "/aired",
      "seasonType": "official",
      "title": "TheTVDB (Aired Order)"
    },
    "dvd": {
      "identifier": "tv.plex.agents.custom.tvdb.dvd",
      "path": "/dvd",
      "seasonType": "dvd",
      "title": "TheTVDB (DVD Order)"
    }
  },
  "cache": {
    "entries": 157,
    "hits": 251,
    "misses": 324,
    "hitRate": 0.437,
    "negativeHits": 0,
    "evictions": 0,
    "upstreamCalls": 162,
    "upstreamErrors": 0,
    "coalesced": 0,
    "maxEntries": 2000,
    "ttl": 3600,
    "episodeTtl": 86400,
    "staticTtl": 604800,
    "negativeTtl": 300
  }
}
```

Note that the provider key (`aired`) and the TheTVDB season type
(`official`) are not the same string. The key and the path are what you use;
the season type is what TheTVDB calls it.

`upstreamCalls` is the number that matters. During a warm scan it should sit
far below Plex's request count. Immediately after a restart the cache is
empty, so a first scan legitimately shows a low hit rate and a high call
count — judge it once it has been running a while.

`coalesced` counts requests that waited on an in-flight call for the same key
instead of making their own.

### `GET /orders`

The live season types from TheTVDB, each flagged with whether this instance
exposes it:

```json
{
  "status": "ok",
  "seasonTypes": [
    {"id": 1, "type": "official", "name": "Aired Order",         "registered": true},
    {"id": 2, "type": "dvd",      "name": "DVD Order",           "registered": true},
    {"id": 3, "type": "absolute", "name": "Absolute Order",      "registered": true},
    {"id": 4, "type": "alternate","name": "Alternate Order",     "registered": true},
    {"id": 5, "type": "regional", "name": "Regional Order",      "registered": false},
    {"id": 6, "type": "altdvd",   "name": "Alternate DVD Order", "registered": false},
    {"id": 7, "type": "alttwo",   "name": "Alternate Order 2",   "registered": false}
  ]
}
```

Read from TheTVDB, not hardcoded. Use it to confirm a season type exists
before adding it to `TVDB_ORDER_PROVIDERS`, and to get the exact spelling for
a `TVDB_ORDER_OVERRIDES` entry.

### `GET /<order>/selftest?q=<show>`

Walks the whole chain for one order — login, season types, search, series
fetch, episode fetch, document mapping — and names the step that broke. `q`
defaults to a known series if you leave it off.

```json
{
  "status": "ok",
  "order": "official",
  "identifier": "tv.plex.agents.custom.tvdb.aired",
  "query": "Firefly",
  "apiKeyConfigured": true,
  "pinConfigured": false,
  "steps": {
    "login": "ok",
    "seasonTypes": ["official", "dvd", "absolute", "alternate",
                    "regional", "altdvd", "alttwo"],
    "search": {"name": "Firefly", "seriesId": "78874", "resultCount": 6},
    "series": "ok",
    "episodes": {"count": 20, "orderServed": "official",
                 "seasons": {"0": 6, "1": 14}},
    "mapped": {
      "show": {"ratingKey": "show-78874", "title": "Firefly",
               "year": 2002, "seasons": 2},
      "firstEpisode": {"ratingKey": "ep-415679", "title": "Serenity",
                       "index": 1, "parentIndex": 0, "absoluteIndex": 15},
      "missingFields": []
    }
  }
}
```

This is the first thing to run after a config change. `orderServed` is worth
reading: if you asked for `dvd` and it says `official`, the fallback fired
because the series has no DVD order.

`missingFields` lists any mapped field that came back empty, which is how you
tell a TheTVDB data gap from a provider bug.

## Plex-facing endpoints

Each registered order mounts the same set under its own prefix:

| Season type | Path |
|---|---|
| `official` | `/aired` |
| `dvd` | `/dvd` |
| `absolute` | `/absolute` |
| `alternate` | `/alternate` |
| `regional` | `/regional` |
| `altdvd` | `/altdvd` |
| `alttwo` | `/alttwo` |
| series default | `/default` |

Note the one that is not a straight copy: the `official` season type is
served at **`/aired`**, because that is what Plex users call it.

Replace `<order>` below with one of those paths.

### `GET /<order>`

The manifest — a `MediaProvider` document. Plex fetches this when you add the
URL under **Settings → Agents → Custom metadata providers**, and the
identifier it carries is what the agent dropdown then offers.

```json
{"MediaContainer": {"size": 1, "MediaProvider": [{
  "identifier": "tv.plex.agents.custom.tvdb.dvd",
  "title": "TheTVDB (DVD Order)",
  "Feature": [
    {"type": "match", "key": "/library/metadata/matches"},
    {"type": "metadata", "key": "/library/metadata"}
  ],
  "Types": [{"type": 2}, {"type": 3}, {"type": 4}]
}]}}
```

Only `match` and `metadata` features exist in the Plex provider API. There is
no scanner hook and no ordering feature — which is the whole reason ordering
is expressed as one provider per season type. See
[Episode Ordering](Episode-Ordering).

Both `/<order>` and `/<order>/` answer, because Plex has been seen to ask for
either.

### `POST /<order>/library/metadata/matches`

Match candidates. Plex posts hints — a title, a filename, sometimes a year,
sometimes a GUID. The provider pulls an id hint out first (`{tvdb-78874}`,
`{imdb-tt0303461}`, `{tmdb-1437}`), and only searches by title if there isn't
one.

Returns a container of `SearchResult` entries with `guid`, `name`, `year` and
a `score`.

Plex matches a **show**, then asks for its seasons with `includeChildren=1` —
it never sends a type-4 episode match.

### `GET /<order>/library/metadata/<ratingKey>`

One item. Keys are:

| Key | Type |
|---|---|
| `show-78874` | show (2) |
| `season-78874-1` | season (3) |
| `ep-415679` | episode (4) |

Anything else 404s rather than guessing — `season-78874` with no number,
`season--3`, `ep-`, and so on.

GUIDs follow `<identifier>://<type>/<ratingKey>`, so a show matched by the
DVD-order provider carries
`tv.plex.agents.custom.tvdb.dvd://2/show-78874`. The TheTVDB series id is
readable straight out of it, which is what makes a future management UI cheap
to build.

### `GET /<order>/library/metadata/<ratingKey>/children`

Seasons of a show, or episodes of a season. Paged — see below.

### `GET /<order>/library/metadata/<ratingKey>/grandchildren`

Episodes of a show, flattened across seasons. Also paged.

### `GET /<order>/library/metadata/<ratingKey>/extras`

Always an empty container. TheTVDB has no trailer data, and an empty
container is the correct answer; omitting the route makes Plex log 404s.

### `GET /<order>/library/metadata/<ratingKey>/images`

Artwork for a show, season or episode. This route exists because Plex asks
for it even though it is not in the manifest's feature list — without it,
real logs showed Plex retrying a 404 eight times per show.

## Paging

Plex sends paging as **query parameters** — `start` and `size` — and
sometimes as the `X-Plex-Container-Start` / `X-Plex-Container-Size` headers.
Query parameters are read first, headers second.

```
GET /dvd/library/metadata/season-78874-1/children?start=0&size=3
GET /dvd/library/metadata/season-78874-1/children?start=3&size=3
```

Every container reports `totalSize` alongside `size` and `offset`, so Plex
knows when to stop.

## Container shape

Two rules that are easy to get wrong and fail silently:

- A nested container is an **object**, never a bare array:
  `{"size": 3, "Metadata": [...]}`.
- An empty `200` is treated by Plex as authoritative — "this show has no
  episodes" — and the resulting `local://` stubs are permanent. So an
  upstream failure must return **5xx or 404**, never an empty success. The
  provider answers `503` when TheTVDB is unreachable for exactly this reason.

More of this in [Plex Provider API Notes](Plex-Provider-API-Notes).
