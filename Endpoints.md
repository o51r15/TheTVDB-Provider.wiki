# Endpoints

The service listens on **8081**. Everything Plex uses lives under a per-order
prefix; the operator endpoints sit at the root.

## Operator endpoints

### `GET /health`

Liveness plus a live picture of the cache. No credentials in the output —
only whether each is set.

```json
{
  "status": "ok",
  "version": "1.0.0",
  "apiKey": true,
  "pin": true,
  "language": "eng",
  "providers": [
    {"order": "official", "path": "/official", "identifier": "tv.plex.agents.custom.tvdb.official"},
    {"order": "dvd", "path": "/dvd", "identifier": "tv.plex.agents.custom.tvdb.dvd"}
  ],
  "overrides": {"78874": "dvd"},
  "cache": {
    "entries": 41,
    "hits": 32,
    "misses": 4,
    "negativeHits": 6,
    "hitRate": 0.88,
    "evictions": 0,
    "upstreamCalls": 4,
    "upstreamErrors": 0,
    "coalesced": 2
  }
}
```

`upstreamCalls` is the number that matters: a Plex scan of a dozen shows
should cost a handful of calls, not a hundred. If it climbs roughly in step
with Plex's request count, caching is not working — see
[Troubleshooting](Troubleshooting).

`coalesced` counts requests that waited on an in-flight call for the same key
instead of making their own. Plex fans out, so this is normally non-zero
during a scan.

### `GET /orders`

The live season types from TheTVDB, each flagged with whether this instance
exposes it:

```json
[
  {"id": 1, "type": "official", "name": "Aired Order", "registered": true,  "path": "/official"},
  {"id": 2, "type": "dvd", "name": "DVD Order", "registered": true,  "path": "/dvd"},
  {"id": 5, "type": "regional", "name": "Regional Order", "registered": false, "path": null}
]
```

Useful for confirming a season type exists before adding it to
`TVDB_ORDER_PROVIDERS` — the list is read from TheTVDB, not hardcoded.

### `GET /<order>/selftest`

Walks the whole chain for one order — login, season types, search, series
fetch, episode fetch, document mapping — and names the step that broke:

```json
{"ok": true, "steps": [
  {"step": "login", "ok": true},
  {"step": "seasonTypes", "ok": true, "count": 7},
  {"step": "search", "ok": true, "query": "Firefly", "results": 3},
  {"step": "series", "ok": true, "id": 78874, "name": "Firefly"},
  {"step": "episodes", "ok": true, "order": "dvd", "count": 14},
  {"step": "map", "ok": true, "show": "Firefly", "firstEpisode": "Serenity"}
]}
```

This is the first thing to run after a config change. It fails loudly at the
step that is actually wrong, rather than leaving you reading Plex's logs to
guess.

## Plex-facing endpoints

Each registered order mounts the same set under its own prefix. Replace
`<order>` with `official`, `dvd`, `absolute`, and so on.

### `GET /<order>`

The manifest — a `MediaProvider` document. Plex fetches this when you add the
URL under **Settings → Agents → Custom metadata providers**, and the
identifier it carries is what the agent dropdown then offers.

```json
{"MediaContainer": {"size": 1, "MediaProvider": [{
  "identifier": "tv.plex.agents.custom.tvdb.dvd",
  "title": "TheTVDB (DVD Order)",
  "version": "1.0.0",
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

Plex matches a **show**, then asks for its seasons with
`includeChildren=1` — it never sends a type-4 episode match.

### `GET /<order>/library/metadata/<ratingKey>`

One item. Keys are:

| Key | Type |
|---|---|
| `show-78874` | show (2) |
| `season-78874-1` | season (3) |
| `ep-297218` | episode (4) |

Anything else 404s rather than guessing — `season-78874` with no number,
`season--3`, `ep-`, and so on.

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
