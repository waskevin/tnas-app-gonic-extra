# gonic for TerraMaster TOS

This repository contains the offline preparation materials for gonic on TerraMaster TOS.

- x86_64 App ID: `gonic-extra-tnas`
- aarch64 App ID: `gonic-extra-tnas-arm64`
- Image: `sentriz/gonic:c9dd2da`
- Data: `/data`

The package is not submitted to TerraMaster. Validate the NAS runtime and both architecture artifacts before any off-hours submission.

## Local compose

```yaml
services:
  gonic:
    image: sentriz/gonic:c9dd2da
    restart: unless-stopped
    ports:
      - "4747:4747"
    volumes:
      - ./app-data:/data
```

Upstream: https://github.com/sentriz/gonic
