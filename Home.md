# tvdb-provider

A Plex metadata provider for TheTVDB, including the DVD, absolute and other
episode orders Plex drops along with TheTVDB on **3 December 2026**.

The [README](https://github.com/o51r15/TheTVDB-Provider) covers installation,
Plex setup and upgrading. These pages are the reference.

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

From 1.3.0, a fanart.tv API key adds fanart.tv's posters, backgrounds, logos
and square art to TheTVDB's, so Plex can offer them under the show's Edit.
It's optional. See [Configuration](Configuration#fanarttv-artwork-optional).

From 1.3.2, each show carries its IMDb, TMDB and TheTVDB ids, so Seerr,
Kometa, Tautulli and similar tools can tell which show it is, and the cache
can be kept in a file so a restart doesn't start it empty. See
[Configuration](Configuration#metadata-shaping) and
[Keeping it across restarts](Configuration#keeping-it-across-restarts).

It runs in Docker (x86-64 and ARM64), or since 1.2.0 as a single Windows exe
attached to each release; see the
[Windows README](https://github.com/o51r15/TheTVDB-Provider/blob/main/windows/README.md).

## Coming from 1.0.0

1.0.0 picked the order by agent, one provider per order. 1.0.1 replaced that
with the per-show menu above. [Episode Ordering](Episode-Ordering#a-correction-to-100)
explains what changed, and the README's **Upgrading** section says what to do.
