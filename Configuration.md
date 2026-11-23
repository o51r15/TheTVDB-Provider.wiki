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
| `TVDB_LANGUAGE` | `eng` | Preferred translation and artwork language, 3-letter TheTVDB code |
| `TVDB_LANGUAGE_FALLBACKS` | `eng` | Tried in order when the preferred language has no translation |
| `TVDB_ARTWORK_LANGUAGE_FILTER` | `true` | Drop artwork in an unwanted language |

Translations are preferred over the base record, because TheTVDB returns a
series' original-language text there. A Japanese show reads in romaji
without this.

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

A provider cannot influence Plex's scanner at all, so an id hint in the
folder name is the only reliable way to pin a show that keeps matching
wrong. `{imdb-…}` and `{tmdb-…}` resolve through `/search/remoteid`, which
covers Sonarr-managed folders that carry no TheTVDB id.

## Metadata shaping

| Variable | Default | What it does |
|---|---|---|
| `TVDB_INCLUDE_CAST` | `true` | Emit a `Role` array |
| `TVDB_INCLUDE_CREW` | `true` | Include non-actor people |
| `TVDB_MAX_CAST` | `40` | Cap on cast entries |
| `TVDB_COLLECTIONS_FROM_NETWORKS` | `false` | A collection per network |
| `TVDB_COLLECTIONS_FROM_GENRES` | `false` | A collection per genre |

## Caching

| Variable | Default | What it does |
|---|---|---|
| `TVDB_CACHE_TTL` | `3600` | General responses |
| `TVDB_EPISODE_CACHE_TTL` | `86400` | Episode lists |
| `TVDB_STATIC_CACHE_TTL` | `604800` | Reference data: season types, artwork types |
| `TVDB_NEGATIVE_CACHE_TTL` | `300` | How long a known-absent record is remembered |
| `TVDB_CACHE_MAX_ENTRIES` | `2000` | Hard ceiling, oldest evicted first |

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

## Service

| Variable | Default | What it does |
|---|---|---|
| `TVDB_API_BASE` | `https://api4.thetvdb.com/v4` | Upstream base URL |
| `TVDB_TIMEOUT` | `30` | Per-request timeout, seconds |
| `TVDB_RETRIES` | `3` | Attempts on transport failure or 5xx |
| `TVDB_TOKEN_TTL` | `2592000` | Forces a re-login before this elapses |
| `TVDB_IDENTIFIER` | `tv.plex.agents.custom.tvdb` | The provider's identifier. Changing it means every show has to match again |
| `TVDB_TITLE` | `TheTVDB` | The agent name in Plex, and the start of each order's name in the Episode ordering menu |
| `TVDB_VERSION` | `1.0.1` | Reported in the manifest |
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
