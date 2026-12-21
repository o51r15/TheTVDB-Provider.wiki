# Troubleshooting

Start with `GET /tvdb/selftest?q=<show>`. It goes through login, season
types, search, the series, its episodes and the mapped output, and tells you
which step broke. That's quicker than guessing from Plex's logs.

Then `GET /health` for the credentials flags and cache counters.

## The agent doesn't appear in Plex

Plex only offers agents whose identifier starts with
`tv.plex.agents.custom.`. Check `TVDB_IDENTIFIER` if you changed it.

Otherwise, in order:

1. Does `curl http://<host>:8081/tvdb` return a `MediaProvider` document?
2. Can the **Plex server** reach that URL? A container on a different Docker
   network, or a `localhost` URL entered into Plex while Plex is itself in a
   container, both fail here.
3. Is the PMS version 1.43.0 or newer? Custom providers do not exist before
   that.
4. Add the URL under **Settings → Metadata Agents → Add Provider**, then
   hard-refresh Plex Web (`Ctrl+Shift+R`) before looking in the library's
   agent dropdown. The list is cached in the browser.

If you're upgrading from 1.0.0, the old `/aired`, `/dvd`, `/absolute` and
`/alternate` URLs are gone. Add `/tvdb` instead.

## An order is missing from the Episode ordering menu

The menu for a show only lists orders that have episodes. If DVD order isn't
there, TheTVDB has no DVD-order episodes for that show. Check the show on
thetvdb.com.

If you've set `TVDB_FULL_ORDERS_ONLY=true`, orders that are missing released
episodes are hidden as well.

If the menu only shows Plex's own entries, or nothing from TheTVDB at all,
check that the library's agent is the one using `/tvdb` as its primary
provider, then refresh the show.

## Startup says the API key was rejected

```
ERROR TheTVDB rejected the API key and no TVDB_PIN is set - a
      user-supported project key needs each subscriber PIN
```

If the message says the key **does not look like a TheTVDB v4 key**, that's
the problem, not the PIN: a v4 key is 36 characters,
`xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`. Copy it again from TheTVDB's API page.
(1.2.0 and later put back dashes that got lost; 1.1.x needs them typed.)

Otherwise, three causes, in rough order of likelihood:

- Missing PIN. v4 keys are per-project. A user-supported key needs each
  end user's subscriber PIN in `TVDB_PIN`.
- Expired key. An invoiced key that was not paid expires after 7 days.
- Wrong key. v3 keys do not work against the v4 API.

The provider distinguishes "key wrong" from "PIN unset" in the message, so
read which one it said. "Could not reach TheTVDB" is different again: the key
wasn't checked at all, usually because of DNS or a firewall.

## Episodes lost their metadata after changing the order

The order you picked doesn't include them: TheTVDB's version of that order
stops short of the show. Set the show back to Aired Order and refresh it. To
stop incomplete orders being offered at all, set `TVDB_FULL_ORDERS_ONLY=true`.

## Episodes are in the wrong order

Check these in order:

- Which order is the show set to? Open the show, **Edit → Advanced →
  Episode ordering**. After changing it, run **Refresh Metadata** on the show.
- Are your files named for that order? Plex matches files by the
  `S01E03` in their names, and a provider can't change that. Files named in
  aired order, with the show set to DVD order, get DVD titles on aired-order
  files.
- Does the show have aired-order episodes at all? With
  `TVDB_ORDER_FALLBACK=true` (the default), a show with none gets TheTVDB's
  default order instead, and the log says so.
- Was the show matched to the right series? A refresh doesn't re-match.
  Use **Fix Match** if the series itself is wrong.

## Episodes are missing, or files sit unmatched

If some files landed as `local://` stubs, that happened at match time and a
refresh will not undo it: a refresh re-fetches metadata for already-matched
items and never re-runs matching. Matching the show again does: **Fix
Match** and pick the same series, or, for a whole library,
`tools/rematch_unmatched.py` (below). Fix the underlying cause first.

Underlying causes worth checking:

- Whole seasons of "Episode 1", "Episode 2"…, often in a library that used
  Plex's own agent before. Before 1.2.1 a season whose show came with a
  `plex://` id, or with only a title, got no match. Update to 1.2.1 or later,
  then run **Fix Match** on the show and pick the same series. Refreshing a
  single episode in such a season logs `Missing parameters for match
  request` in Plex and never finishes; that's the same cause.
- The provider answered an empty `200` during an upstream outage. It should
  answer `503`; if you see empty containers in the logs during an outage,
  that is a bug worth reporting.
- `TVDB_MAX_EPISODE_PAGES` (default 40) truncated a very long series. The log
  says when the guard trips.
- The season type genuinely leaves those episodes out. Specials and
  recap episodes often exist in aired order only.

## Episodes stuck as "Episode 1", "Episode 2"

Seasons that failed to match before 1.2.1 ([#16](https://github.com/o51r15/TheTVDB-Provider/issues/16)) keep their episodes as
placeholders, often with an "Updating Metadata" task that never finishes.
Updating the provider doesn't repair them, because a refresh never
re-matches. To repair a library:

1. Update to 1.3.1 or later. The 1.3.0 script could move a show to the wrong series
   (see "A remake or OVA in place of the show" below).
2. Restart Plex Media Server. While that stuck task is running, Plex
   doesn't answer a re-match at all.
3. Run `tools/rematch_unmatched.py` to list the affected shows, then again
   with `--apply`.

The script finds every show on the provider's agent with unmatched seasons
or episodes, including a show still holding a `plex://` id whose seasons
did match, and matches it again to the series it already has. It reads your
Plex token from `PLEX_TOKEN` and never prints it. It's in the Docker image:

```
read -rs PLEX_TOKEN && export PLEX_TOKEN
docker exec -e PLEX_TOKEN tvdb-provider python tools/rematch_unmatched.py --plex http://<plex-ip>:32400
```

Elsewhere, run it with Python 3.9 or newer; it needs nothing outside the
standard library. If it says a show is still updating, restart Plex and run
it again. A show with nothing matched at all is left out; use **Fix Match**
on that one.

A show still on a `plex://` id is only re-matched when the series its
seasons are on has the show's title and a year within one of the show's.
The script asks the provider for that, at `http://127.0.0.1:8081/tvdb` by
default, which is right inside the container. Run elsewhere, pass
`--provider http://<provider-ip>:8081/tvdb` (or set `TVDB_PROVIDER_URL`). A
show that fails the check, or whose series or Plex entry has no year to
compare, is listed for **Fix Match** and left alone.

## A show or film comes up unmatched

From 1.4.0, automatic matches only take a sure result, a name that fits
within a year (see [Matching](Matching)). Before, Plex took whatever came
first, so some items that used to match, often wrongly, now stay unmatched.
Use **Fix Match**: everything TheTVDB found is listed there, guesses included.
A wrong year on TheTVDB, or a title TheTVDB knows by another name, is the
usual reason.

If Fix Match has nothing right, TheTVDB may not have the title. See the next
entry.

## A title TheTVDB doesn't have

Add it to TheTVDB, or set `TMDB_API_KEY` or `PLEX_TOKEN` so Fix Match can
offer TMDB's or Plex's result for it. Those are listed as `[From TMDB]` and
`[From Plex]`, only when TheTVDB has nothing sure. See
[Fix Match fallback](Fix-Match-Fallback).

If `[From TMDB]` results never appear, check `/health`: `fallback` should
list `tmdb`. A key TMDB refuses is logged once as a warning, without the key.

## Items matched to Plex's data answer 503

Items matched through the Plex fallback need `PLEX_TOKEN` for every refresh.
Without it, or with a token Plex no longer accepts, the provider answers 503
and Plex keeps what it already has and tries again later. Put the token back,
or Fix Match those items to a TheTVDB or TMDB result.

## Plex won't take this provider as a secondary

"The secondary provider's metadata types are not compatible with the primary
provider in the group" means the types don't fit: use `/tvdb` under Plex
Series and `/tvdb/movies` under Plex Movie. See [Movies](Movies).

## Wrong show matched

A provider cannot influence Plex's scanner, so the reliable fix is an id
hint in the folder name:

```
/TV/Firefly (2002) {tvdb-78874}/
```

`{imdb-tt0303461}` and `{tmdb-1437}` also work, resolved through TheTVDB's
remote-id search. Handy for Sonarr-managed folders that carry no TheTVDB id.

Then **Fix match** on the show. Set `TVDB_LOG_LEVEL=DEBUG` first if you want
to see the hint Plex is actually sending; the title Plex sends is often not
the folder name you expect.

### A remake or OVA in place of the show

1.2.1 to 1.3.0 matched a season whose show still had a `plex://` id by
searching the show's title, without its year, and took the first result when
none had the exact name. A series with the same name could get the season:
the 2026 *Magic Knight Rayearth*'s season 1 went to the 1994 series. Its
episodes then show the other series' titles and summaries, and the 1.3.0
repair script re-matched the whole show to that series.

1.3.1 only matches a season to a series with the show's name, uses the year
to choose between series with the same name, then prefers a series whose own
name is the title over one that only has it as a translation, and leaves the
season unmatched when that can't be settled. Two series that both carry the
name, like Doctor Who from 1963 and from 2005, need the year: a season with
none to go on stays unmatched. The year is Plex's `parentYear`, or one in
brackets in the show's title or folder, `Firefly (2002)`; a title that is
itself a number, like `1923`, isn't read as a year.

It doesn't undo a wrong match already made: use **Fix Match** on the show and
pick the right series. Every season matched by title is in the provider's
log as `season match: show <id> found by searching '<title>' (<year>)`, so
`docker logs tvdb-provider 2>&1 | grep "season match"` lists the ones to
check.

### Coming from another agent

Switching a library from Plex's built-in TheTVDB agent shouldn't move any show
to a different series. Plex sends that agent's id with each match, and the
provider uses it before searching by title. If shows do get matched by title,
check the DEBUG log for a `guid` in the match hints. Coming from another
custom provider, Plex didn't send one in testing, so those shows are matched
by title like a new library.

## Posters or titles in the wrong language

Two version-specific cases first:

- Anime episodes in Japanese in an English (or other) library, while the
  show title is right: that's 1.0.x. Update to 1.1.0 or later and Refresh
  Metadata.
- English episode titles in a Japanese library: that's 1.1.0. Update to
  1.1.1 or later and Refresh Metadata.

Otherwise, the language comes from the library's **General** settings in Plex. Check
that first, then Refresh Metadata. If titles stay in one language whatever the
library says, `TVDB_LANGUAGE` is set in your `.env`. That overrides every
library; remove it to let Plex decide. `/health` shows it as
`languageOverride`.

TheTVDB doesn't translate everything. Anything missing in the library's
language comes through in English (or whatever `TVDB_LANGUAGE_FALLBACKS`
says), then the original language. Artwork is ranked by language first, then
by TheTVDB community score, with textless art preferred over a wrong-language
poster.

The filter is not absolute: if filtering would leave an image type empty, the
best available is kept, so a show with only Japanese posters still gets one.
That's deliberate: an empty poster slot is worse than a foreign one.

Titles come from `/series/{id}/translations/{lang}` and episode lists from
`/series/{id}/episodes/{type}/{lang}` where available, because the base
record carries the original-language text.

## The age rating is for the wrong country, or missing

Ratings follow the library's **Advanced → Certification country**. From
1.4.0 that's the only country used: if TheTVDB has no rating for it, the
show gets none. Earlier releases fell back to the show's own country, then
the US, which is how a German library could show a US rating. A rating Plex
shows as `18` for a UK library is sent as `gb/18`.

## No theme music, logo or square art

All three are from 1.3.0, and need a **Refresh Metadata** on the show.

- Theme: off by default from 1.3.1, because Plex's theme library
  currently blocks outside requests. Check
  `https://tvthemes.plexapp.com/<tvdb id>.mp3` in a browser: a Cloudflare
  block page means it's still closed, a 404 means there's no theme for that
  show. If it plays, `TVDB_THEME_MUSIC=true` turns themes back on.
- Logo: from TheTVDB's ClearLogo artwork. A logo in a different language
  from the library is left out, since it's mostly text.
- Square art: from TheTVDB's series icon artwork. Many shows have none.
- fanart.tv art: only with `FANART_API_KEY` set; `/health` shows
  `fanart.enabled`. If you added the Fanart.tv-Provider to the agent, remove
  it: Plex never offers an additional provider's art in its Edit lists.

## Season thumbnails are missing

Before 1.3.1 every season showed its show's poster, whatever TheTVDB had:
seasons were sent a `thumb` without an `Image` list, and Plex only applies
the list. TheTVDB's season posters were still offered under the season's
**Edit → Poster**. Update and run **Refresh Metadata**.

Season posters are artwork type 7, keyed by `seasonId`, and they have to be
matched against the `seasons` rows for the **season type being served**. A
DVD-order season 1 is a different `seasonId` from the aired-order season 1.
If this regresses, that join is where to look.

Not every series has season artwork; Plex falls back to the show poster.

## The API is being hit too hard

Read `/health`:

```json
"cache": {"hits": 32, "misses": 4, "hitRate": 0.88, "upstreamCalls": 4}
```

`upstreamCalls` is the number that matters. A healthy scan has it far below
Plex's request count. 36 Plex requests costing 4 upstream calls is the
measured baseline.

If `upstreamCalls` tracks Plex's request count instead:

- More than one worker. An in-process cache is per-process, so a second
  worker is a second cache. Run `--workers 1 --threads 8`.
- Container restarting. The cache is in memory and starts empty. Check
  the restart count, and from 1.3.2 consider `TVDB_CACHE_FILE` so it's kept
  across restarts.
- TTLs set very low. The defaults are deliberate: episode lists 24h,
  reference data a week.

`coalesced` counts requests that waited on an in-flight call instead of
making their own; during a scan it should be non-zero.

## The cache file isn't being used

The log says `TVDB_CACHE_FILE is set but not in use` and `/health` shows
`cache.file.enabled: false` with the reason under `error`. The usual one is

```
the folder /data is not writable by uid 1000
```

The container runs as uid 1000. A folder Docker made on the host for a bind
mount belongs to root, so give it to that user and restart:

```bash
sudo chown 1000:1000 data && docker compose restart
```

A named volume doesn't need this. The provider works the same without the
file, only with an empty cache after each restart.

## Seerr shows a title as unavailable

Seerr's log says `No Guid metadata for this title. Skipping.` Seerr reads a
show's ids from the list Plex keeps with it, and before 1.3.2 the provider
didn't send that list. Update, then run **Refresh Metadata** on the show (or
the library) so Plex stores the ids, and scan again in Seerr. Refreshing only
the episodes isn't enough; the ids belong to the show. Plex's XML for the
show (`/library/metadata/<ratingKey>` on your Plex server) should then have
`Guid` lines with `imdb://`, `tmdb://` and `tvdb://`.

If Seerr then matches a show to the wrong title, TheTVDB's link to TMDB for
that show is probably wrong. Fix it on TheTVDB, or set `TVDB_GUID_TMDB=false`
so Seerr looks the TMDB id up from the TheTVDB id itself.

## Everything 503s

TheTVDB is unreachable, or the login is failing. `/health` shows the
credential flags, and `/tvdb/selftest` shows which step fails.

The 503 is intentional. See
[Plex Provider API Notes](Plex-Provider-API-Notes) for why an empty success
would be much worse. Plex retries a 5xx; it commits permanently to an empty
200.

Transport failures and 5xx are not negative-cached, so recovery is immediate
once the upstream returns.

## `exec format error` on ARM

The image you pulled has no ARM build. Images are built for `linux/arm64`
from 1.1.1 on, so `:latest` works on a Raspberry Pi 4 or 5 and other ARM64
machines. A pin to `:1.1.0` or earlier is amd64 only. 32-bit ARM
(`armv7`, older Pis or a 32-bit OS) isn't built.

## Logs

```
docker logs -f tvdb-provider
```

`TVDB_LOG_LEVEL=DEBUG` logs every request Plex sends, including match hints
and the `episodeOrder` it asked for. That's what you want for a matching or
ordering problem, and far too noisy for anything else. Credentials
are never logged at any level.

## Reporting a bug

Include the output of `/health` and `/tvdb/selftest?q=<show>` (neither
contains credentials), the Plex version, the episode order the show is set
to, and for a matching problem, the DEBUG line showing the hint Plex sent.
