# Hermes Docker Deployment

Reference for running Hermes in Docker (gateway mode) on a server.

## Official Image

```
image: nousresearch/hermes-agent:v0.42.1  # pin version for reproducibility
```

- `stable` / `latest` = moving tags, avoid for production
- `main` = development builds
- Version tag or digest for reproducible deployments

## Compose Template (Production)

```yaml
services:
  hermes:
    image: nousresearch/hermes-agent:v0.42.1
    container_name: hermes
    restart: unless-stopped
    command: gateway run

    ports:
      - "127.0.0.1:9120:9120"   # Webapp UI
      - "127.0.0.1:8642:8642"   # API Server

    volumes:
      - ${HOME}/.hermes:/root/.hermes   # config + data
      - ./workspace:/workspace          # shared workspace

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

## Environment File (.env)

```env
API_SERVER_ENABLED=true
API_SERVER_HOST=0.0.0.0
API_SERVER_KEY=CHANGE_ME  # generate: openssl rand -hex 32
```

**Do not** put dashboard auth here — legacy dashboard is deprecated.

## Config (config.yaml at /root/.hermes/config.yaml)

```yaml
webapp:
  enabled: true
  host: 0.0.0.0
  port: 9120
  public_url: ""          # empty = relative paths, works with SSH tunnel
  auth:
    enabled: true
    username: "admin"
    password: "CHANGE_ME"  # or bcrypt hash
```

## Network Tier Placement

| Tier | Role | Hermes? |
|------|------|---------|
| Data | Postgres, Redis, vector DB | ❌ (unless Hermes needs external DB)
| **Apps** | Backend services, **Hermes** | ✅ |
| Gateway | Traefik, Nginx, TLS termination | ❌ (Hermes behind gateway)
| Core | Monitoring, logging, auth | ❌ |

Create external networks once:
```bash
docker network create apps-tier
docker network create data-tier
```

## Ports

| Port | Service | Use Case |
|------|---------|----------|
| 9120 | Webapp | Browser UI (chat, skills, memory, profiles)
| 8642 | API Server | Programmatic access (local Hermes ↔ server, scripts)

Both run in same process (`gateway run` + s6). Disabling one saves ~3 MB RAM — not worth it.

## Remote Access (Tailscale + SSH Tunnel)

```bash
ssh -N \
  -L 9120:127.0.0.1:9120 \
  -L 8642:127.0.0.1:8642 \
  user@tailscale-ip
```

Then:
- Webapp: http://localhost:9120
- API: http://localhost:8642

## Local ↔ Server Connection

```bash
# On local Hermes (this machine)
hermes profile create server --api-url http://localhost:8642 --api-key <API_SERVER_KEY>
```

## Resource Tuning Workflow

```bash
# 1. Deploy conservative (2g/1.5cpu)
# 2. Run real workload 30 min
# 3. Check actual usage
docker stats hermes --no-stream
# 4. Reduce mem_limit/cpus to 80% of peak
# 5. Repeat until stable
```

Minimum realistic after tuning: 1.5–2GB RAM, 1.0–1.5 CPU.

## First-Time Setup

```bash
# Fresh install
docker compose run --rm hermes setup

# Existing data: backup ~/.hermes first, then mount
```

## Common Pitfalls

| Pitfall | Fix |
|---------|-----|
| Config at `~/.hermes/config.yaml` not picked up | Mount to `/root/.hermes`, not `/opt/data` |
| `public_url: "http://localhost:9120"` breaks over tunnel | Use `public_url: ""` for relative paths |
| Dashboard auth env vars (`HERMES_DASHBOARD_BASIC_AUTH_*`) | Use `webapp.auth` in config.yaml instead |
| Using `stable` tag in production | Pin to version tag or digest |
| No healthcheck | Add curl healthcheck on `:8642/health` |
| Exposing ports to 0.0.0.0 | Bind to `127.0.0.1` only, use SSH tunnel |
| Missing external networks | `docker network create apps-tier data-tier` first |

## Verification

```bash
# Health
docker compose ps
curl -f http://localhost:8642/health

# Networks
docker network inspect apps-tier
docker network inspect data-tier

# Logs
docker compose logs -f hermes
```