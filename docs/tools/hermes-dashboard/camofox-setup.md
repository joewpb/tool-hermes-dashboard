# Camofox Anti-Detection Browser Setup

Camofox wraps [Camoufox](https://github.com/jo-inc/camofox-browser) (a Firefox fork with C++ fingerprint spoofing) as a local REST API server on port 9377. Hermes routes browser tools through it to avoid bot detection.

## Quick Setup

```bash
# Clone and install
git clone https://github.com/jo-inc/camofox-browser ~/camofox-browser
cd ~/camofox-browser && npm install

# Configure Hermes
# In ~/.hermes/.env:
CAMOFOX_URL=http://localhost:9377

# In ~/.hermes/config.yaml:
# browser:
#   cloud_provider: camofox

# Start manually
cd ~/camofox-browser && npm start
# Or via systemd (see references/systemd-units.md in hermes-workspace skill)
```

## Health Check

```bash
curl http://localhost:9377/health
# → {"ok":true,"engine":"camoufox","browserConnected":true,...}
```

## Docker Alternative

If Docker is available to the user:
```bash
docker pull jo-inc/camofox-browser
docker run -d --name camofox --restart unless-stopped \
  -p 9377:9377 -e CAMOFOX_PORT=9377 \
  jo-inc/camofox-browser
```

## Browser Fingerprint

Camofox presents as Firefox 135 on Linux:
```
User-Agent: Mozilla/5.0 (X11; Linux x86_64; rv:135.0) Gecko/20100101 Firefox/135.0
```

This is distinct from the default local Chromium (agent-browser) fingerprint and better at evading anti-bot detection on sites like Google, Cloudflare-protected pages, and e-commerce platforms.

## Config Flags

| Setting | Env Var | Effect |
|---------|---------|--------|
| `browser.cloud_provider` | — | Set to `camofox` to route browser tools through Camofox |
| `browser.camofox.managed_persistence` | — | When true, cookies/logins survive agent restarts |
| — | `CAMOFOX_URL` | Server URL (default: `http://localhost:9377`) |
| — | `CAMOFOX_USER_ID` | Externally managed userId for tab sharing |
| — | `CAMOFOX_SESSION_KEY` | Session key for tab matching |

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| "Cannot connect to Camofox at http://localhost:9377" | Server not running | Start with `npm start` in camofox-browser dir |
| Browser tool not using Camofox (Firefox-based) | `CAMOFOX_URL` not set or `cloud_provider` wrong | Check .env has `CAMOFOX_URL`, config has `cloud_provider: camofox` |
| Config changes not taking effect | Env vars loaded at process start | Run `/reload` in Hermes session to reload .env |
| Docker permission denied | User not in docker group | Use npm start instead (no Docker needed) |
