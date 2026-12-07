# gonic for TerraMaster TOS

This repository contains the offline preparation materials for gonic on TerraMaster TOS.

- x86_64 App ID: `gonic-extra-tnas`
- aarch64 App ID: `gonic-extra-tnas-arm64`
- Image: `sentriz/gonic:c9dd2da`
- Data: `/data`
- Media paths: `/music`, `/podcasts`, `/playlists`, `/cache`

The package is not submitted to TerraMaster. Validate the NAS runtime and both architecture artifacts before any off-hours submission.

## Local compose

```yaml
services:
  gonic:
    image: sentriz/gonic:c9dd2da
    restart: unless-stopped
    ports:
      - "4747:80"
    volumes:
      - ./app-data:/data
      - ./music:/music:ro
      - ./podcasts:/podcasts
      - ./playlists:/playlists
      - ./cache:/cache
    environment:
      - GONIC_MUSIC_PATH=/music
      - GONIC_PODCASTS_PATH=/podcasts
      - GONIC_PLAYLIST_PATH=/playlists
      - GONIC_CACHE_PATH=/cache
```

Upstream: https://github.com/sentriz/gonic
- App IDs: `gonic-extra-tnas`, `gonic-extra-tnas-arm64`
- Package version: `1.0.2`
