# Troubleshooting

Start with `GET /<order>/selftest`. It walks login → season types → search →
series → episodes → mapping and names the step that broke, which saves
reading Plex's logs to guess.

Then `GET /health` for the credentials flags and cache counters.

## The agent doesn't appear in Plex

Plex only offers agents whose identifier starts with
`tv.plex.agents.custom.` — check `TVDB_IDENTIFIER` if you changed it.

Otherwise, in order:

1. Does `curl http://<host>:8081/dvd` return a `MediaProvider` document?
2. Can the **Plex server** reach that URL? A container on a different Docker
   network, or a `localhost` URL entered into Plex while Plex is itself in a
   container, both fail here.
3. Is the PMS version 1.43.0 or newer? Custom providers do not exist before
   that.
4. Add the URL under **Settings → Agents → Custom metadata providers**, then
   reload the settings page before looking in the library's agent dropdown.

Each registered order is a separate URL. Add the ones you want.

## Only some of the orders show up

By design — `TVDB_ORDER_PROVIDERS` defaults to
`official,dvd,absolute,alternate`. Check `/orders`: it lists every season
type TheTVDB actually offers, each flagged `registered`. Add the type to
`TVDB_ORDER_PROVIDERS` and restart.

`aired` is accepted as an alias for `official`; a type not in TheTVDB's own
list is ignored with a warning.

## Startup says the API key was rejected

```
ERROR TheTVDB rejected the API key and no TVDB_PIN is set - a
      user-supported project key needs each subscriber PIN
```

Three causes, in rough order of likelihood:

- **Missing PIN.** v4 keys are per-project. A user-supported key needs each
  end user's subscriber PIN in `TVDB_PIN`.
- **Expired key.** An invoiced key that was not paid expires after 7 days.
- **Wrong key.** v3 keys do not work against the v4 API.

The provider distinguishes "key wrong" from "PIN unset" in the message, so
read which one it said.

## Episodes are in the wrong order

First: which agent is the library actually using? The order comes from the
agent, not from Plex's **Episode ordering** dropdown — that dropdown belongs
to Plex's own agents. See [Episode Ordering](Episode-Ordering).

If the agent is right but the order isn't:

- Check `TVDB_ORDER_OVERRIDES` — a per-series override beats the provider's
  own order, by design.
- Check whether the series has that order at all. With
  `TVDB_ORDER_FALLBACK=true` (the default), an empty order falls back to the
  series' default and the log says so. The 2023 *One Piece* has 35 aired
  episodes and zero in dvd or absolute, so a DVD-order library serves aired
  order for it and nothing is wrong.
- Changing the agent does not re-match. Run **Match** on the show, not
  **Refresh metadata**.

## Episodes are missing, or files sit unmatched

If some files landed as `local://` stubs, that happened at match time and a
refresh will not undo it: a refresh re-fetches metadata for already-matched
items and never re-runs matching. The only reliable fix is to remove the
files from the library and re-add them, after the underlying cause is fixed.

Underlying causes worth checking:

- The provider answered an empty `200` during an upstream outage. It should
  answer `503`; if you see empty containers in the logs during an outage,
  that is a bug worth reporting.
- `TVDB_MAX_EPISODE_PAGES` (default 40) truncated a very long series. The log
  says when the guard trips.
- The season type genuinely omits those episodes — specials and
  recap episodes often exist in aired order only.

## Wrong show matched

A provider cannot influence Plex's scanner, so the reliable fix is an id
hint in the folder name:

```
/TV/Firefly (2002) {tvdb-78874}/
```

`{imdb-tt0303461}` and `{tmdb-1437}` also work, resolved through TheTVDB's
remote-id search — handy for Sonarr-managed folders that carry no TheTVDB id.

Then **Fix match** on the show. Set `TVDB_LOG_LEVEL=DEBUG` first if you want
to see the hint Plex is actually sending; the title Plex sends is often not
the folder name you expect.

## Posters or titles in the wrong language

Set `TVDB_LANGUAGE` (3-letter TheTVDB code, e.g. `eng`) and
`TVDB_LANGUAGE_FALLBACKS`. Artwork is ranked by language first, then by
TheTVDB community score, with textless art preferred over a wrong-language
poster.

The filter is not absolute: if filtering would leave an image type empty, the
best available is kept, so a show with only Japanese posters still gets one.
That is deliberate — an empty poster slot is worse than a foreign one.

Titles come from `/series/{id}/translations/{lang}` where available, because
the base record carries the original-language text.

## Season thumbnails are missing

Season posters are artwork type 7, keyed by `seasonId`, and they have to be
matched against the `seasons` rows for the **season type being served** — a
DVD-order season 1 is a different `seasonId` from the aired-order season 1.
If this regresses, that join is where to look.

Not every series has season artwork; Plex falls back to the show poster.

## The API is being hit too hard

Read `/health`:

```json
"cache": {"hits": 32, "misses": 4, "hitRate": 0.88, "upstreamCalls": 4}
```

`upstreamCalls` is the number that matters. A healthy scan has it far below
Plex's request count — 36 Plex requests costing 4 upstream calls is the
measured baseline.

If `upstreamCalls` tracks Plex's request count instead:

- **More than one worker.** An in-process cache is per-process, so a second
  worker is a second cache. Run `--workers 1 --threads 8`.
- **Container restarting.** The cache is in-memory and starts empty. Check
  the restart count.
- **TTLs set very low.** The defaults are deliberate: episode lists 24h,
  reference data a week.

`coalesced` counts requests that waited on an in-flight call instead of
making their own; during a scan it should be non-zero.

## Everything 503s

TheTVDB is unreachable, or the login is failing. `/health` shows the
credential flags; `/<order>/selftest` names the step.

The 503 is intentional — see
[Plex Provider API Notes](Plex-Provider-API-Notes) for why an empty success
would be much worse. Plex retries a 5xx; it commits permanently to an empty
200.

Transport failures and 5xx are not negative-cached, so recovery is immediate
once the upstream returns.

## Logs

```
docker logs -f tvdb-provider
```

`TVDB_LOG_LEVEL=DEBUG` adds every match hint Plex sends, which is what you
want for a matching problem and far too noisy for anything else. Credentials
are never logged at any level.

## Reporting a bug

Include the output of `/health` and `/<order>/selftest` (neither contains
credentials), the Plex version, the library's agent, and — for a matching
problem — the DEBUG line showing the hint Plex sent.
