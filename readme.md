Docker Compose file for running [cloudflare/cloudflared](https://hub.docker.com/r/cloudflare/cloudflared)
---
### Usage
``` bash
# Replace {token} in compose.yaml with a token provided from Cloudflare
vim compose.yaml

# Create a new docker network, matching the name in compose.yaml
docker network create -d bridge app-tunnel-network

# Run `docker compose up` with the detached mode option
docker compose up -d
```