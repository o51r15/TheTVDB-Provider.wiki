# Episode Ordering

This is why the project exists. If your anime or DVD-order shows stopped
updating when Plex dropped TheTVDB, this is the page.

## What Plex is removing

From **3 December 2026** TheTVDB is no longer a metadata source in Plex, after
Plex and TheTVDB's owner didn't agree new terms.

Plex says nothing gets deleted: existing libraries and metadata stay as they
are, and the built-in TheTVDB agent stops working. Shows in aired order mostly
carry on, because TMDB has aired order too.

DVD and absolute order are the real loss. In Plex they only ever came from
TheTVDB. TMDB episode groups are the planned replacement, but there's no date
for them and no promise they'll cover the same orders.

TheTVDB's API isn't going away, only Plex's licence to it. With your own key
the data is still there, and this provider serves it.

## How it works

Every show the provider returns includes a `SeasonType` list: the TheTVDB
orders that show has. This is real output for Firefly:

```json
"SeasonType": [
  {"id": "tvdbAiring",   "source": "tvdb", "tag": "Aired",    "title": "TheTVDB (Aired Order)"},
  {"id": "tvdbDvd",      "source": "tvdb", "tag": "DVD",      "title": "TheTVDB (DVD Order)"},
  {"id": "tvdbAbsolute", "source": "tvdb", "tag": "Absolute", "title": "TheTVDB (Absolute Order)"}
]
```

Plex shows the `title` values under the show's **Edit → Advanced → Episode
ordering**. When you pick one and refresh, Plex asks for the show again with
the order's `id` attached:

```
GET /tvdb/library/metadata/show-78874?episodeOrder=tvdbDvd&includeChildren=1 ...
```

After that, Plex fetches seasons and episodes by key alone, with no order
attached. So the order goes into the keys: `season-78874-dvd-1`,
`ep-297999-dvd`.

If no order is chosen, the provider serves aired order.

### Only orders that apply are listed

The menu for a show lists only the orders that have episodes. Most shows have
just aired order, some have two or three.

TheTVDB sometimes has an order that stops short: the same numbering as aired
order, with episodes left out. Those are listed by default, and if you pick
one, the episodes it's missing come up without metadata. Set
`TVDB_FULL_ORDERS_ONLY=true` to only list orders that include every episode
released so far, not counting specials.

## A correction to 1.0.0

1.0.0 registered a provider per order (`/aired`, `/dvd`, `/absolute`,
`/alternate`) and made you pick the order by picking the agent, with
`TVDB_ORDER_OVERRIDES` for per-show exceptions. This page used to explain why
that was the only option.

It wasn't. I missed the `SeasonType` part of Plex's provider docs, which is
exactly the per-show menu this page said couldn't be done. 1.0.1 removes the
per-order providers and the overrides, and uses Plex's menu instead.

## The season types

TheTVDB has seven, read from its `/seasons/types` list rather than written
into the code:

| TheTVDB id | Type | TheTVDB name | Id sent to Plex |
|---|---|---|---|
| 1 | `official` | Aired Order | `tvdbAiring` |
| 2 | `dvd` | DVD Order | `tvdbDvd` |
| 3 | `absolute` | Absolute Order | `tvdbAbsolute` |
| 4 | `alternate` | Alternate Order | `tvdbAlternate` |
| 5 | `regional` | Regional Order | `tvdbRegional` |
| 6 | `altdvd` | Alternate DVD Order | `tvdbAltdvd` |
| 7 | `alttwo` | Alternate Order 2 | `tvdbAlttwo` |

Aired order is the type `official` on TheTVDB. `GET /orders` lists the types
TheTVDB currently has, and since it's an authenticated call that needs no
series id, it's also the quickest way to check your key works.

## Firefly

Fox aired the pilot third, so Firefly is a good test. Same records, three
orders:

| Episode ordering | Season 1 starts with | Episodes |
|---|---|---|
| TheTVDB (Aired Order) | The Train Job | 14 in season 1, 6 specials in season 0 |
| TheTVDB (DVD Order) | Serenity | 14 in season 1, 3 specials in season 0 |
| TheTVDB (Absolute Order) | Serenity | One run of 15. TheTVDB counts the 2005 film as number 15 |

## Your files still decide which episode is which

Plex matches files by the season and episode numbers in their names, and no
provider can change that. If your files are named in aired order and you
switch the show to DVD order, `S01E01` becomes Serenity, so the DVD title
lands on the file that's actually The Train Job. Name the files for the order
you pick.

## When aired order is empty

TheTVDB notes that episodes don't have to exist in every season type. With
`TVDB_ORDER_FALLBACK=true` (the default), a show with no episodes in aired
order gets TheTVDB's default order for that show instead of coming back
empty. Plex treats an empty answer as final rather than retrying, so an empty
show would stay empty. The log says when the fallback is used.

This only applies to aired order. If you pick an order from the menu, you get
that order. Since the menu only lists orders that have episodes, that's
always something, though unless `TVDB_FULL_ORDERS_ONLY` is on, it may not be
every episode.

## Absolute order and season numbers

In absolute order TheTVDB gives a continuous episode number and no real
season, so everything goes in **season 1**, which is how Plex treats absolute
order too. The absolute number is also sent as `absoluteIndex`.

## Switching an existing library

Changing a library's agent isn't free. Plex's own migration note says
existing shows aren't changed until you refresh, that a refresh can visibly
change a lot of metadata (locked fields are kept), and that you can switch
back.

It doesn't say what happens to watch state, view counts, collections or
playlists. Try it on a test library before converting one you care about.

Coming from Plex's built-in TheTVDB agent, shows keep the same series: Plex
sends the old agent's id with each match and the provider matches on it.

Also, **a refresh never re-matches.** Items that failed to match are stored as
`local://` stubs and stay that way. Only a new scan of a file Plex hasn't
seen, or a manual **Fix Match**, creates a new match.

## Shows matched to TMDB

A show matched to TMDB through the [Fix Match fallback](Fix-Match-Fallback) has aired order only. Its Episode ordering menu has nothing from TheTVDB, since it isn't on TheTVDB.
