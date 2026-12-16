---
name: hermes-deployment
category: devops
description: 'Deploy Hermes Agent server: Docker Compose, SSH, nginx.'
version: "1.0.0"
author: "architect"
license: "MIT"
metadata:
  hermes:
    tags: ["docker", "compose", "hermes", "deployment", "nginx", "ssh-tunnel"]
    related_skills: []
---

# Hermes Agent Server Deployment

## When to Use
- Setting up Hermes Agent on a server (VPS, bare metal, home lab) via Docker Compose
- Connecting local Hermes CLI to remote Hermes instance
- Configuring reverse proxy (nginx/Traefik/Caddy) for Webapp access

## Procedure

### 1. Server-Side Docker Compose

**File: `compose.yaml`**
```yaml
services:
  hermes:
    image: nousresearch/hermes-agent:v0.42.1  # pin version, not stable/latest
    container_name: hermes
    restart: unless-stopped
    command: gateway run

    ports:
      - "127.0.0.1:9120:9120"   # Webapp (localhost only, SSH tunnel)
      - "127.0.0.1:8642:8642"   # API (localhost only, SSH tunnel)

    volumes:
      - ${HOME}/.hermes:/root/.hermes   # config + data
      - ./workspace:/workspace

    env_file:
      - .env

    mem_limit: 2g        # start conservative, tune down after baseline
    cpus: 1.5

    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8642/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 20s

    logging:
      driver: json-file
      options:
        max-size: "5m"
        max-file: "2"

    networks:
      - apps-tier
      - data-tier

networks:
  apps-tier:
    external: true
  data-tier:
    external: true
```

**File: `.env`**
```env
API_SERVER_ENABLED=true
API_SERVER_HOST=0.0.0.0
API_SERVER_KEY=CHANGE_ME  # generate: openssl rand -hex 32
```

**File: `config.yaml` (mounted to `/root/.hermes/config.yaml`)**
```yaml
webapp:
  enabled: true
  host: 0.0.0.0
  port: 9120
  public_url: "https://your-domain.com"  # set for reverse proxy asset loading

dashboard:
  basic_auth:
    username: "admin"
    password_hash: "CHANGE_ME"  # bcrypt hash: python3 -c "import bcrypt; print(bcrypt.hashpw(b'PASS', bcrypt.gensalt()).decode())"
```

### 2. Network Setup (Run Once on Server)
```bash
docker network create apps-tier
docker network create data-tier
```

### 3. Deploy
```bash
cd /opt/hermes
docker compose run --rm hermes setup  # first time only
docker compose up -d
docker compose logs -f hermes
```

### 4. Verify Ports
```bash
docker exec hermes ss -tlnp | grep -E ':8642|:9120'
# Must show both ports LISTEN on 0.0.0.0
```

### 5. Reverse Proxy (nginx on gateway tier)
- nginx container MUST join `apps-tier` network
- Upstream: `http://hermes:9120` (container name + container port)
- Required headers: `Host`, `X-Real-IP`, `X-Forwarded-For`, `X-Forwarded-Proto`
- WebSocket upgrade headers for real-time chat:
  ```nginx
  proxy_http_version 1.1;
  proxy_set_header Upgrade $http_upgrade;
  proxy_set_header Connection "upgrade";
  ```
- SSL termination at nginx, proxy HTTP to upstream

### 6. Local ↔ Server Connection
Establish SSH tunnel from local machine to server:
```bash
# Forward API (8642) and Webapp (9120) ports
ssh -N -L 8642:127.0.0.1:8642 -L 9120:127.0.0.1:9120 user@tailscale-ip
```

### 7. Local Hermes Profile
```bash
# Create profile pointing to tunneled API
hermes profile create server \
  --api-url http://localhost:8642 \
  --api-key <API_SERVER_KEY_FROM_SERVER_ENV>

# Use it
hermes chat --profile server "hello"
```

### 8. Resource Tuning (After Baseline)
```bash
# Monitor actual usage
docker stats hermes --no-stream
# Reduce mem_limit/cpus to 80% of observed peak
```

## Pitfalls

| Pitfall | Why | Fix |
|---------|-----|-----|
| Using `webapp.auth` with plain password | Hermes v0.40+ expects `dashboard.basic_auth.password_hash` (bcrypt) | Use correct config keys, generate hash |
| Binding ports to `0.0.0.0` on host | Exposes to LAN/public; security risk | Bind to `127.0.0.1`, use SSH tunnel |
| `network_mode: host` | Breaks container DNS, no network isolation | Use bridge networks (`apps-tier`, `data-tier`) |
| Legacy dashboard env vars (`HERMES_DASHBOARD_*`) | Deprecated, ignored by Webapp | Use `config.yaml` with `dashboard.basic_auth` |
| Missing `public_url` in config | Webapp assets load from wrong origin behind reverse proxy | Set `public_url: "https://your-domain.com"` |
| Reverse proxy to `localhost:9120` | `localhost` in container = container itself | Proxy to `hermes:9120` on shared Docker network |
| nginx not on `apps-tier` network | Cannot resolve `hermes` container name | Add `networks: [apps-tier]` to nginx compose |
| Using `stable`/`latest` image tag | Moving tag, unreproducible deployments | Pin exact version: `v0.42.1` or digest |
| No healthcheck | Container marked healthy before Webapp ready | Add healthcheck on `/health` endpoint |
| Forgetting WebSocket headers | Real-time chat breaks silently | Add `Upgrade`/`Connection` headers in nginx |

## References
- `references/config-templates.md` — starter configs for compose.yaml, .env, config.yaml
- `references/nginx-template.md` — nginx site config with WebSocket support

## Version Pinning
Always pin image version. Check latest at: https://github.com/NousResearch/hermes-agent/releases
Current verified: `v0.42.1`

## Architecture Notes
- Single container, multi-agent via s6-overlay (native Hermes profiles)
- Webapp integrated in gateway — no separate dashboard service
- File-based storage (JSON/SQLite) in `/root/.hermes` — no external DB needed
- API server (8642) for programmatic access, Webapp (9120) for browser UI
- Both share same process — disabling one saves ~3MB RAM only