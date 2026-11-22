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

There is no scanner hook, no ordering feature, no agent-preferences
mechanism, and no way to add a setting to Plex's own UI. If you want a
behaviour toggle, it lives in your service's environment, not in Plex.

The identifier **must** start with `tv.plex.agents.custom.` or Plex rejects
the registration outright.

`Types` are numeric: `1` movie, `2` show, `3` season, `4` episode. Declare
every type you serve — a provider that declares only `2` will never be asked
for a season.

## Paging arrives as query parameters

The documented mechanism is the `X-Plex-Container-Start` /
`X-Plex-Container-Size` headers. In practice Plex sends `start` and `size`
as **query parameters** at least as often:

```
/library/metadata/season-78874-1/children?start=3&size=3
```

Read both, query parameters first. A provider that only reads the headers
returns the whole list every time, and Plex quietly re-processes the first
items on every page.

Clamp `size` — a zero or negative value should not become an empty page by
accident — and always report `totalSize` so Plex knows where the list ends.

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
keeps explicit tuples — `TITLE_KEYS`, `FILE_KEYS`, `YEAR_KEYS`, `GUID_KEYS` —
rather than reaching for one name and hoping.

Log the raw hint at `DEBUG`. When a show matches wrong, the hint is the only
evidence of what Plex actually asked for.

## Plex never sends an episode match

Despite type 4 being declarable and matchable in principle, Plex's flow is:

1. match the **show**
2. fetch the show's **seasons** with `includeChildren=1`
3. fetch each season's **episodes**

It never posts a type-4 match request. So episode matching is entirely a
function of the ordering you serve under `/children` — which is exactly why
one provider per season type works as an ordering mechanism.

## An empty 200 is authoritative, and permanent

If a provider answers a children request with `{"size": 0, "Metadata": []}`,
Plex believes it: this season genuinely has no episodes. It then writes
`local://` stubs for the files it could not place.

Those stubs are **permanent**. A metadata refresh re-reads the provider but
does **not** re-run matching, so once a file is a `local://` stub it stays
one until the item is removed from the library and re-added.

The practical rule: never turn an upstream failure into an empty success.
Return `503` when the upstream is unreachable and `404` when the record
genuinely does not exist. A 5xx makes Plex retry later; an empty 200 makes
Plex commit to a wrong answer forever.

## A refresh is not a re-match

Worth repeating on its own, because it shapes every recovery procedure:

- **Refresh metadata** — re-fetches documents for items already matched.
- **Match / Fix match** — re-runs the match step.
- Changing the library's agent does not re-match anything by itself.

So a configuration fix that changes *which* record a file maps to needs a
match, not a refresh. And the only reliable way to clear `local://` stubs is
to remove and re-add the files.

## `/images` is requested but undocumented

Plex asks for `/library/metadata/<key>/images` for shows, seasons and
episodes. It is not in the feature list and not in any documentation found,
but the requests are real, and a 404 is retried hard — eight times per show
in the logs that prompted this note.

Implement it. Likewise `/extras`: return an empty container rather than
letting it 404.

## Rating keys are yours, but constrain them

Plex treats the rating key as an opaque string and round-trips it. It becomes
part of a URL path, so:

- keep it to a safe character set and validate on the way in
- make it parseable without ambiguity — `show-<id>`, `season-<id>-<n>`,
  `ep-<id>` here
- reject anything that does not parse, rather than guessing. `season-78874`
  with no number is not "season 1"; it is a bug upstream of you, and
  answering it hides the bug.

## Concurrency

Plex fans out aggressively during a scan: many parallel requests for the same
show, the same season, the same artwork. Two consequences:

- **Coalesce in-flight work.** Without single-flight, ten parallel requests
  for one series are ten upstream calls.
- **One process, many threads.** An in-process cache plus single-flight is
  per-process, so a second worker is a second cache with its own misses.
  This provider runs gunicorn with `--workers 1 --threads 8` deliberately.

The symptom of getting this wrong is a `/health` hit rate that looks fine but
an `upstreamCalls` count that tracks Plex's request count.

## Agents are library-level

The agent is a property of the library. Plex's own *ordering* setting is
per-show, but a provider cannot read or influence it — a forum answer put it
plainly: the TVDB id is used to match the show as a whole, and Plex still
applies the ordering set in its own UI to the episodes.

So for a provider, per-show behaviour has to come from the provider's own
configuration. Here that is `TVDB_ORDER_OVERRIDES`.
