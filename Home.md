# tvdb-provider

Plex metadata provider for TheTVDB, and for the episode orderings Plex
removes on **3 December 2026**.

The [README](https://github.com/o51r15/TheTVDB-Provider) covers installation
and Plex setup. These pages are the reference material.

- **[Configuration](Configuration)** — every environment variable, with
  defaults and the reason it exists.
- **[Endpoints](Endpoints)** — the HTTP surface each provider path exposes.
- **[Episode Ordering](Episode-Ordering)** — the season types, what Plex is
  actually losing, and how per-series overrides work. Start here if you came
  for DVD or absolute order.
- **[Plex Provider API Notes](Plex-Provider-API-Notes)** — undocumented
  behaviour of Plex's provider API, each entry recorded from a failure it
  caused.
- **[Troubleshooting](Troubleshooting)** — start here when nothing matches.

## The short version

A provider cannot add an entry to Plex's episode-ordering dropdown; the
contract exposes only `metadata` and `match`. So each TheTVDB season type is
registered as its own provider with its own identifier, and **choosing the
agent is how you choose the order**.

| Path | Season type | Agent name in Plex |
|---|---|---|
| `/aired` | `official` | TheTVDB (Aired Order) |
| `/dvd` | `dvd` | TheTVDB (DVD Order) |
| `/absolute` | `absolute` | TheTVDB (Absolute Order) |
| `/alternate` | `alternate` | TheTVDB (Alternate Order) |

`TVDB_ORDER_OVERRIDES=78874:dvd` adds per-series exceptions, so a single
library can hold aired-order shows and absolute-order anime at the same time.
