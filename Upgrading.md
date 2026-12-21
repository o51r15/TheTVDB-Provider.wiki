# Upgrading

`docker compose pull && docker compose up -d` gets the newest release. What changed in each one is in the [release notes](https://github.com/o51r15/TheTVDB-Provider/releases). Most releases need nothing more than a Refresh Metadata on a library. These need more.

## 1.4.0

Movies are a second provider. To use them, add `http://<host>:8081/tvdb/movies` in Plex and make a movie agent with it as primary; see [Movies](Movies). Shows at `/tvdb` keep their identifier, so nothing about an existing TV library changes on its own.

Automatic matches now only take a sure result (82 or more, see [Matching](Matching)). Before, Plex applied whatever came first, at any score. A few items that matched before, some of them wrongly, may come up unmatched after a new scan; Fix Match them.

Age ratings now come only from the library's certification country. Before, a show with no rating for that country got the show's own country's rating or the US one, so a German library could show a US rating. Now it shows none. You'll see the change on the next Refresh Metadata.

Episode guest stars, directors and writers are on by default (`TVDB_EPISODE_PEOPLE=true`). Plex only loads episodes through their season, so this is the only way they reach episodes. It costs one TheTVDB call per episode the first time, cached for a day after; set it to `false` to save those calls.

TMDB and Plex can be added to Fix Match for titles TheTVDB lacks. Nothing happens unless you set `TMDB_API_KEY` or `PLEX_TOKEN`; see [Fix Match fallback](Fix-Match-Fallback).

## 1.3.2

Run **Refresh Metadata** on your TV libraries so shows get their IMDb, TMDB and TheTVDB ids. Refreshing a library covers its shows; refreshing only episodes doesn't. The cache file is off unless you set `TVDB_CACHE_FILE`, see [Keeping the cache across restarts](Configuration#keeping-it-across-restarts).

## 1.3.1

Updating doesn't undo a show matched to the wrong series by 1.2.1 to 1.3.0 ([#16](https://github.com/o51r15/TheTVDB-Provider/issues/16)). Use **Fix Match** in Plex on those. The provider log names every season it matched by title (`season match: show … found by searching`), which helps find them.

## 1.3.0

If you added the Fanart.tv-Provider to an agent, take it out and set `FANART_API_KEY` on this provider instead.

## 1.2.1

Episodes already stuck as "Episode 1", "Episode 2" stay that way until they're matched again. See [Recovering unmatched seasons](Troubleshooting#episodes-stuck-as-episode-1-episode-2).

## 1.1.0

`TVDB_LANGUAGE` changed meaning. It used to be the language for everything, defaulting to English. Now each library uses the language set in its own Plex settings (**Edit Library → General**), and `TVDB_LANGUAGE` is an override: if it's set, every library gets that language no matter what Plex asks for. If you set it only because there was no other way to get your language, take it out of your `.env` and let Plex decide. If you left it alone, nothing changes for an English library.

Age ratings change too. 1.0.x sent whichever rating TheTVDB listed first, which for some shows was another country's, so a US library could get a UK "18" where it should have had TV-MA. Ratings now follow the library's certification country, so expect some to change on the next Refresh Metadata.

## From 1.0.0

1.0.0 registered one provider per order (`/aired`, `/dvd`, `/absolute`, `/alternate`), and you picked the order by picking the agent. That was a mistake: I believed a provider couldn't add anything to Plex's Episode ordering menu, and Plex's provider docs describe exactly that menu. 1.0.1 replaced them with a single provider at `/tvdb`, and dropped `TVDB_ORDER_PROVIDERS` and `TVDB_ORDER_OVERRIDES`, since the order is now set per show in Plex.

The new provider has a new identifier, so Plex treats it as a different agent and shows need to match again. Try it on a small test library before moving a big one. To keep the 1.0.0 behaviour, pin the image to `ghcr.io/o51r15/tvdb-provider:1.0.0`.
