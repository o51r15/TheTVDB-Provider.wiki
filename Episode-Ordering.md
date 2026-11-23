# Episode Ordering

This is the reason the project exists. If you came here because your anime
or DVD-order shows stopped updating, this is the page.

## What Plex is removing

On **3 December 2026** TheTVDB stops being a metadata source in Plex, after
Plex and TheTVDB's owner failed to agree new terms.

Plex's position: nothing is deleted, existing libraries and metadata stay as
they are, and the legacy TheTVDB agent stops working. Finished shows on aired
order mostly carry on untouched.

The narrower, sharper problem:

> DVD and absolute orders exist in Plex today **only** through TheTVDB.

TMDB episode groups are the stated replacement. They have no ship date, Plex
has not promised they reproduce every TheTVDB order, and Plex's own advice to
anyone depending on alternate ordering was to keep using TheTVDB — which is
the thing being switched off.

So aired-order libraries are fine. Anime and DVD-order collections are the
casualties.

**TheTVDB's API is not going away.** Only Plex's licence to it lapsed. With
your own key the ordering data is still there, and this provider serves it
back.

## Why ordering is the agent, not a dropdown

A Plex metadata provider declares its capabilities as `Feature` entries, and
there are two: `metadata` and `match`. There is no ordering feature, no
preferences hook that Plex reads for this, and no way to add an entry to the
**Episode ordering** list in a library's Advanced pane — that list belongs to
Plex's own agents.

Worth knowing, because it rules out the obvious workarounds:

- A `{tvdb-121361}` folder hint or a `.plexmatch` file changes **matching**,
  not ordering. From the Plex forums: *"The TVDB id is just used to match the
  show as a whole, Plex will still use the episode ordering you have set
  above to match the episodes themselves."*
- Episode ordering **is** settable per show (the show's Advanced pane), but
  the **agent is library-level only** — there is no per-show agent override.
- A provider has no influence on a library it is not the agent for.

What a provider *can* do is register more than one identifier. So each season
type becomes its own provider, and the agent dropdown becomes the ordering
picker.

## The season types

Read from `/seasons/types` rather than hardcoded — there are seven, and two
are easy to miss:

| id | type | TheTVDB name | Provider path | Registered by default |
|---|---|---|---|---|
| 1 | `official` | Aired Order | `/aired` | yes |
| 2 | `dvd` | DVD Order | `/dvd` | yes |
| 3 | `absolute` | Absolute Order | `/absolute` | yes |
| 4 | `alternate` | Alternate Order | `/alternate` | yes |
| 5 | `regional` | Regional Order | `/regional` | no |
| 6 | `altdvd` | Alternate DVD Order | `/altdvd` | no |
| 7 | `alttwo` | Alternate Order 2 | `/alttwo` | no |

Note **aired order is the type `official`**, not `default`. `default` is
TheTVDB's shorthand for whichever order a given series calls its own; it is
offered at `/default` for anyone who wants that instead of a fixed order.

`GET /orders` lists what TheTVDB currently offers and which are registered on
your deployment. It is also the cheapest proof your key works, being an
authenticated call that needs no series id.

Change the set with `TVDB_ORDER_PROVIDERS`:

```
TVDB_ORDER_PROVIDERS=official,dvd,absolute,alternate,altdvd
```

`aired` is accepted as an alias for `official`.

## Firefly, the canonical case

Fox aired the pilot third. Same series, same records, three orders:

| Agent | Episodes | S01E01 |
|---|---|---|
| TheTVDB (Aired Order) | 20 | The Train Job |
| TheTVDB (DVD Order) | 17 | Serenity |
| TheTVDB (Absolute Order) | 15 | Serenity |

The counts differ because specials are grouped differently: aired order
carries six in season 0, DVD order three, absolute order none — absolute is a
continuous run of the 15 real episodes.

## Mixed libraries: per-series overrides

Plex binds one agent per library, so a library pointed at `/official` serves
aired order to everything in it. That is wrong for the handful of shows you
watch in DVD or absolute order — and those shows are usually the whole reason
you came here.

Rather than forcing a library per order, ordering is overridable per series.
The pattern is: **point the library at the order most of it needs, then name
the exceptions.**

```yaml
services:
  tvdb-provider:
    image: ghcr.io/o51r15/tvdb-provider:1.0.0
    environment:
      - TVDB_ORDER_OVERRIDES=78874:dvd,81797:absolute,121361:dvd
    env_file:
      - .env
```

One library, one agent, aired order as the house default, and three shows
served otherwise. Pick whichever direction gives the shorter list — if most of
the library is DVD order and six shows are not, point it at `/dvd` and
override those six to `official`.

Keeping the overrides in `environment:` and the API key in `.env` is the
convenient split: the overrides are the part you edit, the key is the part
that should not be in a file you might paste somewhere. `environment:` and
`env_file:` merge, with `environment:` winning on a conflict.

### The format

Comma-separated `seriesId:seasonType` pairs, read once at startup.

Whitespace around either side is stripped and the season type is lowercased,
so `78874 : DVD` is accepted. A malformed pair is reported and skipped rather
than taking the whole mapping down, because this is the setting most likely to
be hand-edited:

```
TVDB_ORDER_OVERRIDES: ignoring 'bogus', expected <seriesId>:<seasonType>
```

### Finding the series id

It is the numeric TheTVDB id, not the URL slug. Three places it is visible:

- the series page on thetvdb.com — the id is listed in the sidebar
- Sonarr, if the show is managed there — the series' `tvdbId`
- your own folder name, if you already tag them `{tvdb-78874}`

### Applying a change

1. Edit the value and restart: `docker compose up -d`
2. Check what was actually parsed — `GET /health` reports `orderOverrides`.
   A pair that is not in that output was skipped.
3. **Fix Match** the affected show in Plex. Not Refresh: a refresh re-fetches
   metadata for items already matched and never re-runs matching, and changing
   a show's order changes which episode each file maps to. Files already
   stored as `local://` stubs do not recover either way — those have to be
   removed from the library and re-added.

### Two things to know before leaning on it

**The override is global to the container, not per-provider.** It is one
environment variable, read by every registered order, and it wins
unconditionally over the provider's own order. With `78874:dvd` set, series
78874 is served in DVD order through `/official` as well. If two libraries
genuinely need the same series in different orders, that needs a second
container on a different port with its own configuration.

**The season type is not validated against TheTVDB's list.** A typo such as
`dvdd` parses fine, produces an empty order upstream, and then falls back to
the series default (see below). So it fails quietly in the direction of
"nothing appears to have happened" rather than erroring. `/orders` lists the
valid type strings.

### Where this stops scaling

It is a flat hand-edited list and each entry costs you a lookup. Comfortable
for a dozen shows, tedious at fifty. Past that, a second library pointed at
`/dvd` or `/absolute` is the better shape — you are no longer describing
exceptions, you are describing a second collection.

## When an order is empty

TheTVDB's own note is that *"episodes don't have to exist within every season
type"*. Plenty of series have no DVD or absolute ordering at all — the 2023
live-action *One Piece* has 35 episodes in aired order and **zero** in both
dvd and absolute.

Left alone, that season would come back empty, and Plex treats an empty
container as authoritative rather than something to retry — the show would
simply look empty.

So `TVDB_ORDER_FALLBACK` (default `true`) serves the series' default order
when the requested one holds nothing, and logs which series it did that for.
Set it to `false` if you would rather see the gap than a silent substitution.

## Absolute order and season numbers

In absolute order TheTVDB returns a continuous episode number and no
meaningful season, so everything lands in **season 1** — which is what
absolute ordering means to Plex too. The original aired season and episode
are still available on each episode record, and the absolute number is also
emitted as `absoluteIndex`.

## A caution about switching an existing library

Changing the agent on a library that already has matched items is not free.
Plex's own migration note says existing shows are not changed until you
refresh, that a refresh "can result in visible changes to much of the
metadata on existing items" with locked fields preserved, and that you can
revert at any time.

What it does **not** say is what happens to watch state, view counts,
collections or playlists. That is undocumented, so test on a throwaway
library before converting one you care about.

Also: **a refresh never re-matches.** Items that failed to match are stored
as `local://` stubs permanently; only a fresh scan of a file Plex has not
seen, or a manual **Fix Match**, creates a new binding.
