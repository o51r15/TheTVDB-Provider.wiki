# tvdb-provider

A Plex metadata provider for TheTVDB, including the DVD, absolute and other
episode orders that Plex loses when it drops TheTVDB on **3 December 2026**.

The [README](https://github.com/o51r15/TheTVDB-Provider) covers installation
and Plex setup. These pages are the reference.

- **[Configuration](Configuration)**: every environment variable, its default
  and why it's there
- **[Endpoints](Endpoints)**: the HTTP side, with real sample output
- **[Episode Ordering](Episode-Ordering)**: how orders get from TheTVDB into
  Plex's Episode ordering menu. Start here if you came for DVD or absolute
  order
- **[Plex Provider API Notes](Plex-Provider-API-Notes)**: undocumented
  behaviour in Plex's provider API, mostly found by having things break
- **[Troubleshooting](Troubleshooting)**: start here when nothing matches

## The short version

There's one provider, at `/tvdb`. Each show tells Plex which TheTVDB episode
orders it has, and Plex lists them under the show's **Edit → Advanced →
Episode ordering**. You pick the order per show, the same way you did with
Plex's built-in TheTVDB agent.

Since 1.1.0 each library also gets its own language and rating country from
its Plex settings, so one provider can serve libraries in different
languages. See [Configuration](Configuration).

## A correction to 1.0.0

1.0.0 was built on the belief that a provider can't add anything to Plex's
Episode ordering menu. So it registered a separate provider for each order
(`/aired`, `/dvd`, `/absolute`, `/alternate`), and you picked the order by
picking the agent, plus a `TVDB_ORDER_OVERRIDES` list for exceptions.

That was wrong. Plex's provider documentation describes a `SeasonType` list on
the show response that does exactly this, and we missed it. 1.0.1 uses it, and
the per-order providers and the overrides list are gone. If you're on 1.0.0,
see **Upgrading from 1.0.0** in the README.
