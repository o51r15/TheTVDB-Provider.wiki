# Plex Provider API Notes

Field notes on Plex's custom metadata provider API (PMS 1.43.0+), gathered
while building this provider and its sibling. The API is barely documented, so
most of what follows was learned from Plex's actual request log rather than
from a spec.

Everything here is about the *protocol*, not about TheTVDB.

## What a provider can and cannot do

A provider is an HTTP service. Plex fetches a manifest from it, and the
manifest declares `Feature` entries. **Only two feature types exist:**

| Feature | Meaning |
|---|---|
| `match` | Plex posts hints, you return candidates |
| `metadata` | Plex asks for an item by rating key, you return a document |

There's no scanner hook, no agent-preferences mechanism, and no way to add a
general setting to Plex's UI. If you want a behaviour toggle, it lives in your
service's environment, not in Plex.

There is one exception, and 1.0.0 missed it: **episode orders**. A show
document can carry a `SeasonType` list, and Plex puts its entries in the
show's Episode ordering menu. See below.

The identifier **must** start with `tv.plex.agents.custom.` or Plex rejects
the registration outright.

`Types` are numeric: `1` movie, `2` show, `3` season, `4` episode. Declare
every type you serve. A provider that declares only `2` will never be asked
for a season.

## Paging arrives as query parameters

The documented way is the `X-Plex-Container-Start` and
`X-Plex-Container-Size` headers. On GETs, Plex sends the same names as
**query parameters**:

```
/library/metadata/show-78874/extras?X-Plex-Container-Size=50&X-Plex-Container-Start=0
```

Read both, query parameters first. A provider that only reads the headers
returns the same slice for every page, and Plex walks through the offsets
getting identical results without complaining.

Plex sometimes sends a size of 0 just to read `totalSize`, so don't turn 0
into 1. Always report `totalSize` so Plex knows where the list ends.

## Nested containers are objects, never arrays

This one fails silently, which is the worst kind.

```json
"Metadata": [{
  "ratingKey": "show-78874",
  "Children": {"size": 2, "Metadata": [ ... ]}
}]
```

Not `"Children": [ ... ]`. A bare array is accepted by the HTTP layer and
then ignored, so you get a show with no seasons and no error anywhere.

The same holds for `Role`, `Genre`, `Country` and friends when nested inside
an item.

## Hint keys are inconsistent

A match POST does not have a stable schema. Across observed requests the
title arrives as `title` or `name`; the filename as `filename` or `file`;
the year as `year`, sometimes embedded in the title, sometimes absent. GUIDs
turn up under `guid` and inside a `Guid` array.

So read every plausible key and take the first non-empty one. This provider
keeps explicit lists (`TITLE_KEYS`, `FILE_KEYS`, `YEAR_KEYS`) rather than
reaching for one name and hoping, and reads GUIDs from `guid`, `guids` and
`Guid`.

## What Plex sends about the previous agent

Captured from Plex 1.43.5. When a library is switched from the built-in
TheTVDB agent, the match POST carries the old agent's GUID as a single string
in `guid`:

```json
{"type": 2, "title": "Abby's", "year": 2019,
 "guid": "com.plexapp.agents.thetvdb://354020?lang=de", ...}
```

The `?lang=` is the old agent's language, not the library's. Coming from
another custom provider, there's no `guid` at all, only the title, year and
filename. `plex://` GUIDs from Plex's own agents weren't seen on a show
match, but a **season** match from a library that used Plex's own agent
carries the show's `plex://` id as its parent ([#16](https://github.com/o51r15/TheTVDB-Provider/issues/16)), so a season match can't
rely on a TheTVDB id being there. This provider falls back to the show's
title, then its folder name.

A season match carries the show's year too. Captured on Plex 1.43, for a show
another agent had matched:

```
{'type': 3, 'parentTitle': 'Chicago Med', 'parentYear': 2015,
 'parentGuid': 'imdb://tt4655480', 'index': 12, 'includeChildren': 1,
 'episodeOrder': 'tvdbAiring', 'filename': '...'}
```

From 1.3.1 an IMDb or TMDB `parentGuid` is looked up by id before any title
search, and `parentYear` decides between series with the same name.

## Language and country arrive with every request

Plex sends the library's language and certification country on every call:
as `X-Plex-Language` and `X-Plex-Country` query parameters on a GET, and as
headers on a match POST. The language can be `de` or `de-DE`, and the
country is two letters (`DE`, `GB`). The language is the library's General
setting; the country is under Advanced.

For ratings, Plex accepts a country prefix: `gb/18` sent for a UK library
is shown as `18`. US ratings are sent bare (`TV-MA`).

Log the raw hint at `DEBUG`. When a show matches wrong, the hint is the only
evidence of what Plex actually asked for.

## Plex never sends an episode match

Type 4 can be declared, but Plex's flow is:

1. match the **show**
2. fetch the show's **seasons** with `includeChildren=1`
3. fetch each season's **episodes**

It never posts a type-4 match. So which episode a file lands on depends
entirely on the numbering you serve for the seasons.

## Episode orders: `SeasonType` and `episodeOrder`

This is the part 1.0.0 got wrong. A show document can include a `SeasonType`
list:

```json
"SeasonType": [
  {"id": "tvdbAiring", "source": "tvdb", "tag": "Aired", "title": "TheTVDB (Aired Order)"},
  {"id": "tvdbDvd",    "source": "tvdb", "tag": "DVD",   "title": "TheTVDB (DVD Order)"}
]
```

Plex lists the `title` values in the show's **Edit → Advanced → Episode
ordering**. `id` has to be plain ASCII. When the user picks one and refreshes,
Plex sends it back on the show request as `episodeOrder`. Plex's metadata docs
call the parameter `episodeOrdering`, but what Plex 1.43.5 actually sent was
`episodeOrder`:

```
GET /library/metadata/show-78874?episodeOrder=tvdbDvd&includeChildren=1&updating=1&...
```

Two things that matter:

- Plex only sends the order on the show request. It then fetches each
  season by key, with no order attached. So the order has to be in the season
  and episode keys, or the second request has no way to know it.
- An order the show doesn't have should return no seasons, per Plex's
  docs. Which means you shouldn't list an order that has no episodes behind
  it, or the user can pick it and get an empty show. TheTVDB does have empty
  orders, so check before listing.

## An empty 200 is authoritative, and permanent

If a provider answers a children request with `{"size": 0, "Metadata": []}`,
Plex believes it: this season genuinely has no episodes. It then writes
`local://` stubs for the files it could not place.

Those stubs survive refreshes. A metadata refresh re-reads the provider but
does **not** re-run matching, so a `local://` stub stays one until the show
is matched again (Fix Match, or `PUT /library/metadata/<id>/match?guid=…`)
or the item is removed from the library and re-added.

The practical rule: never turn an upstream failure into an empty success.
Return `503` when the upstream is unreachable and `404` when the record
genuinely does not exist. A 5xx makes Plex retry later; an empty 200 makes
Plex commit to a wrong answer forever.

## A refresh is not a re-match

Worth repeating on its own, because it shapes every recovery procedure:

- Refresh metadata re-fetches documents for items already matched.
- Match / Fix match re-runs the match step.
- Changing the library's agent does not re-match anything by itself.

So a configuration fix that changes *which* record a file maps to needs a
match, not a refresh. Re-matching a show to the GUID it already has re-runs
matching for its seasons and episodes, which clears their `local://` stubs.

One catch, seen on Plex 1.43.5: a season whose match failed can leave an
"Updating Metadata" activity stuck at -1%. While it's stuck, a re-match
request for that show gets no answer at all. Restarting Plex Media Server
clears it, and the re-match then works.

## Artwork, themes and people

Image `type` values Plex accepts: `coverPoster`, `background`, `snapshot`,
`clearLogo` and `backgroundSquare`. Plex shows `clearLogo` as the show's
**Logo** and `backgroundSquare` as **Square Art**. There's no banner type:
banners sent as anything else were never stored, so this provider stopped
sending them in 1.3.0.

Plex applies art from the `Image` list, not from a bare `thumb`. Until 1.3.1
seasons were sent only a `thumb`, and every season in Plex showed its show's
poster; with the same posters in an `Image` list they were applied on the next
refresh. Send the list on every route that returns the item: the item itself,
its parent's `Children` and the season match. Plex applies the first image
of each type, so only send a type you want applied; this provider sends
fanart.tv's 500x281 season thumbnails on `/images` only, where they're offered
under **Edit → Background** but don't replace the show's backdrop.

For episodes the type is `snapshot`, which is what Plex's provider docs name.
A still sent as `coverPoster` on `/images` was left out of the episode's
**Edit → Poster** list; as `snapshot` it's listed and selected. Episode
thumbnails were set from the episode's own `snapshot` either way.

The Edit dialog's Poster, Background, Logo and Square Art lists come from the
**primary** provider only. Opening one makes Plex call the primary's `/images`;
an additional provider in the same agent is never asked. All an additional
provider's art can do is fill a slot that's empty, with its first image. So a
separate artwork-only provider can't offer choices; the art has to come from
the primary, which is why fanart.tv is built into this one and the
Fanart.tv-Provider was retired.

A show's `theme` is a URL to an MP3. Plex stores it and plays it; Plex's own
theme library is `https://tvthemes.plexapp.com/<tvdb id>.mp3`. Only send a
URL that exists. As of December 2026 that host blocks outside requests
(Cloudflare 403), so this provider's themes are off by default.

People go in four arrays: `Role` (with `role` for the character), `Director`,
`Writer` and `Producer`. Plex keeps episode people from a season's `Children`
on a show refresh, not only from a single-episode request.

## `/images` is requested but undocumented

Plex asks for `/library/metadata/<key>/images` for shows, seasons and
episodes. It is not in the feature list and not in any documentation found,
but the requests are real, and a 404 is retried hard, eight times per show
in the logs that prompted this note.

Implement it. Likewise `/extras`: return an empty container rather than
letting it 404.

## Rating keys are yours, but constrain them

Plex treats the rating key as an opaque string and round-trips it. It becomes
part of a URL path, so:

- keep it to a safe character set and validate on the way in
- make it parseable without ambiguity: `show-<id>`,
  `season-<id>-<order>-<n>` and `ep-<id>-<order>` here
- reject anything that does not parse, rather than guessing. `season-78874`
  with no number is not "season 1"; it is a bug upstream of you, and
  answering it hides the bug.

## Concurrency

Plex fans out aggressively during a scan: many parallel requests for the same
show, the same season, the same artwork. Two consequences:

- Coalesce in-flight work. Without single-flight, ten parallel requests
  for one series are ten upstream calls.
- One process, many threads. An in-process cache plus single-flight is
  per-process, so a second worker is a second cache with its own misses.
  This provider runs gunicorn with `--workers 1 --threads 8` deliberately.
  The optional cache file from 1.3.2 sits behind the memory cache and
  doesn't change this.

The symptom of getting this wrong is a `/health` hit rate that looks fine but
an `upstreamCalls` count that tracks Plex's request count.

## Outside ids go in `Guid`, and only a show refresh stores them

A provider's item has two kinds of id. `guid` (lower case) is the provider's
own name for it, `tv.plex.agents.custom.tvdb://show/show-78874`. `Guid`
(capital G) is a list of the same show's ids elsewhere, as
`{"id": "imdb://tt0303461"}` entries. Plex's own TV agent fills that list,
and Plex's example provider does too.

Tools that look shows up by those ids read the list, not the `guid`. Seerr
treats any `tv.plex.agents.custom.…://` guid like Plex's own `plex://` one:
it skips the guid and reads `Guid`, and with no list it logs "No Guid
metadata for this title. Skipping." Up to 1.3.1 this provider sent no list,
so Seerr skipped every show.

Plex stores the list from the show's metadata answer. Checked on 1.43.5:
refreshing a show's episodes left the show without it; a Refresh Metadata
on the show itself stored all three ids. A library refresh does the same for
every show in it.

## Agents are library-level, orders are per show

The agent is set on the library, and there's no per-show agent override. The
episode order is set per show, and a provider fills that menu through
`SeasonType`. 1.0.0 had this backwards: it treated the order as something only
the agent could decide, and worked around it with one agent per order and a
per-series override list.

## The primary provider does the match

Seen on Plex 1.43.6, December 2026. Within an agent, only the primary
provider is asked for matches. With Plex Movie as a secondary under this
provider, Fix Match listed only this provider's results and never searched
Plex Movie; the secondary only filled in fields after the primary had
matched. In a library on this provider, picking another agent's result in
Fix Match stored that result's guid, and Plex then asked this provider about
it anyway, so none of the other agent's metadata arrived.

That matches what Plex has said: the developer who posted Plex's
announcement describes the primary as the provider "used for matching", and
in a later thread, "The primary provider you use is the one that provides
the match." Applying a match (`PUT /library/metadata/<id>/match`) sends only
`guid`, `name` and `year`. This is why the
[Fix Match fallback](Fix-Match-Fallback) exists. We'd be glad to be shown a
supported way around it.

## Fix Match is marked `manual=1`

A match Plex makes by itself and one you start from Fix Match arrive at the
same endpoint. The Fix Match one carries `manual=1`, which is how a provider
can treat them differently. This one gives automatic matches only sure
results, since Plex applies a custom provider's top result at any score (we
saw it take a 50).

## Plex sends no token

Requests from Plex to a provider carry no Plex token, so a provider can't
call back into Plex as the user. Anything that needs Plex's API needs its
own token, set by the user.

## Episodes only arrive through their season

Plex loads episodes through `/children` of their season, or a show's
`/grandchildren`. In testing it never fetched an episode on its own during a
season load, so anything an episode should show (guest stars, directors,
writers, its own ids) has to be in the season's list. That's why this
provider fetches each episode's full record when a season loads.

## A secondary's types must fit the primary's

Seen on Plex 1.43.6. A provider declaring movies and shows together was
refused as a secondary under Plex Movie and under Plex Series: "The secondary
provider's metadata types are not compatible with the primary provider in
the group." Split into a TV provider and a movie provider, each was accepted.
Changing an existing provider's types needs Plex to reread it
(`PUT /media/providers/metadata/<id>?uri=…`), or remove and add it again.

## Plex waits about 90 seconds

Plex's announcement thread gives roughly 90 seconds per request before Plex
gives up. A provider whose upstream is slow should answer 503 well before
that, rather than letting requests queue. This one stops retrying a login
for 30 seconds after TheTVDB can't be reached, and answers 503 at once
meanwhile.

## Artwork has to be at a public URL

From Plex 1.43.5, Plex only fetches images from public addresses; a
forum report showed private ones refused. Every image this provider sends is
an `https` URL on TheTVDB, fanart.tv or TMDB, including paths TheTVDB gives
without a host, which are made full URLs.
