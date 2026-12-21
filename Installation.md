# Installation

The provider is one small web service. Plex has to reach it over your network, and it should stay on your LAN: Plex sends custom providers unauthenticated requests, and Plex itself advises against a public provider for now.

## Docker Compose

```bash
# 1. Get the compose file
mkdir -p ~/tvdb-provider
curl -o ~/tvdb-provider/docker-compose.yml \
  https://raw.githubusercontent.com/o51r15/TheTVDB-Provider/main/docker-compose.yml

# 2. Add your TheTVDB key
cd ~/tvdb-provider
echo 'TVDB_API_KEY=your-key-here' > .env
echo 'TVDB_PIN=' >> .env            # your subscriber PIN, if your key needs one

# 3. Set TZ in docker-compose.yml to your time zone, then start it
docker compose up -d
```

Check it: `http://your-server:8081/tvdb` should return a `MediaProvider` document. `http://your-server:8081/orders` makes an authenticated call to TheTVDB, so if it answers, your key and PIN work.

To update: `docker compose pull && docker compose up -d`. Before updating across releases, check [Upgrading](Upgrading).

The compose file:

```yaml
services:
  tvdb-provider:
    image: ghcr.io/o51r15/tvdb-provider:latest   # or pin a version, e.g. :1.4.0
    container_name: tvdb-provider
    restart: unless-stopped
    ports:
      - "8081:8081"        # 8081 so it can sit next to another provider on 8080
    environment:
      - TZ=America/New_York  # your time zone
    env_file:
      - .env
    # volumes:               # optional, see "Keeping the cache" below
    #   - ./data:/data
```

## Unraid

The app is in Community Applications: search for tvdb-provider. The template asks for your TheTVDB key and PIN, and has fields for the optional keys (fanart.tv, TMDB, your Plex token) and the main switches. Any other setting on [Configuration](Configuration) can be added to the template as a variable. Point Plex at `http://<unraid-ip>:8081/tvdb`, and `/tvdb/movies` for movies.

## Windows

No Docker? Each release from 1.2.0 on has a single-file `tvdb-provider-<version>-windows.exe` attached. Run it once to create its settings file, put your key in it, and run it again. [windows/README.md](https://github.com/o51r15/TheTVDB-Provider/blob/main/windows/README.md) has the details.

## From source

```bash
git clone https://github.com/o51r15/TheTVDB-Provider.git && cd TheTVDB-Provider
pip install -r requirements.txt
cp .env.example .env                        # add your TVDB_API_KEY
TVDB_API_KEY=... python3 wsgi.py            # dev
gunicorn --bind 0.0.0.0:8081 --workers 1 --threads 8 wsgi:app
```

Run one worker. The cache lives in process memory, so a second worker means a second cache, double the calls to TheTVDB, and a `/health` that reports whichever worker answered. Threads handle the concurrency fine. The optional cache file doesn't change this: it sits behind the memory cache and is only meant for one process.

## Keeping the cache

The cache is in memory unless `TVDB_CACHE_FILE` is set, so a restart starts it empty. In Docker, mount a folder and point the setting into it; the container runs as uid 1000, so a host folder needs `chown 1000:1000`, while a named volume works as it is. Details on [Configuration](Configuration#keeping-it-across-restarts).

## Docker images

| Tag | Built | Changes? |
|---|---|---|
| `ghcr.io/o51r15/tvdb-provider:dev` | On every push to `main` | Yes, follows the latest commit |
| `ghcr.io/o51r15/tvdb-provider:latest` | On tagged releases | Yes, follows the newest release |
| `ghcr.io/o51r15/tvdb-provider:1.4.0` | For that release | No. Pin to this |

Image tags have no `v` in front, even though git tags do: `git tag v1.4.0` builds `:1.4.0`. `:dev` is where changes land first and can break.

Every tag is built for `linux/amd64` and `linux/arm64` (from 1.1.1 on), so the same image name works on an x86 server, a Raspberry Pi 4 or 5, an Apple silicon Mac, or an ARM NAS. Docker picks the right one.
