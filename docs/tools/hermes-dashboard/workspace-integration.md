# Hermes Workspace Integration

Full recipe for setting up [hermes-workspace](https://github.com/outsourc-e/hermes-workspace) alongside an existing Hermes Agent installation. Assumes Tailscale for remote access.

## Architecture

```
http://<tailscale-ip>:3000 (Workspace UI — main entry point)
       ├── Gateway API :8642 (chat, sessions, memory, skills, terminal)
       └── Dashboard   :9119 (sessions, config, cron, skills, kanban)
```

## Prerequisites

- Hermes Agent installed (git-based, at `~/.hermes/hermes-agent`)
- Node.js >= 22, git, curl
- Tailscale running
- All services bind to `0.0.0.0` for Tailscale reachability
- `--insecure` on dashboard (Tailscale provides encryption)

## Step 1: Enable Gateway API Server

Add to `~/.hermes/.env`:
```
API_SERVER_ENABLED=true
API_SERVER_HOST=0.0.0.0
API_SERVER_KEY=<generate with: python3 -c "import secrets; print(secrets.token_urlsafe(32))">
GATEWAY_ALLOW_ALL_USERS=true
```

Restart gateway: `systemctl --user restart hermes-gateway.service`

Verify: `curl http://127.0.0.1:8642/health` → `{"status":"ok","platform":"hermes-agent"}`

If the gateway logs `Refusing to start: API_SERVER_KEY is required`, the key is missing — add it and restart again.

## Step 2: Fix Dashboard for Remote Access

Ensure the dashboard runs WITHOUT `--tui` (workspace has its own chat):
```bash
hermes dashboard --host 0.0.0.0 --no-open --insecure
```

The `/api/auth/me` endpoint must return 200, not 401, in `--insecure` mode. If it returns 401, patch `hermes_cli/dashboard_auth/routes.py`:
```python
@router.get("/api/auth/me", name="auth_me")
async def api_auth_me(request: Request):
    auth_required = getattr(request.app.state, "auth_required", False)
    sess = getattr(request.state, "session", None)
    if sess is None:
        if not auth_required:
            return {
                "user_id": "anonymous",
                "email": "",
                "display_name": "Anonymous (insecure)",
                "org_id": "",
                "provider": "none",
                "expires_at": None,
            }
        raise HTTPException(status_code=401, detail="Unauthorized")
    # ... normal session return
```

## Step 3: Install Workspace

```bash
# Install pnpm (if corepack unavailable)
npm install -g pnpm
export PATH="$HOME/.hermes/node/bin:$PATH"

# Clone and build
git clone https://github.com/outsourc-e/hermes-workspace.git ~/hermes-workspace
cd ~/hermes-workspace
pnpm install
pnpm build
```

## Step 4: Configure Workspace

Create `~/hermes-workspace/.env`:
```
HERMES_API_URL=http://<tailscale-ip>:8642
HERMES_DASHBOARD_URL=http://<tailscale-ip>:9119
HERMES_API_TOKEN=<same-as-API_SERVER_KEY>
HERMES_AGENT_PATH=/home/hermes/.hermes/hermes-agent
HOST=0.0.0.0
HERMES_PASSWORD=<generate-strong-secret>
COOKIE_SECURE=0
TRUST_PROXY=1
```

**Critical:** The workspace's `server-entry.js` reads from `process.env` directly — it does NOT auto-load `.env`. Create a wrapper script:

```bash
#!/bin/bash
# ~/hermes-workspace/start.sh
set -e
cd /home/hermes/hermes-workspace
export PATH="/home/hermes/.hermes/node/bin:$PATH"
set -a
source /home/hermes/hermes-workspace/.env
set +a
export HOST=0.0.0.0
export COOKIE_SECURE=0
export TRUST_PROXY=1
export NODE_OPTIONS="--max-old-space-size=2048"
exec node server-entry.js
```

`chmod +x ~/hermes-workspace/start.sh`

## Step 5: Systemd Persistence

### Dashboard service (`~/.config/systemd/user/hermes-dashboard.service`):
```ini
[Unit]
Description=Hermes Agent Web Dashboard
After=network-online.target
Wants=network-online.target
StartLimitIntervalSec=0

[Service]
Type=simple
ExecStart=/home/hermes/.hermes/hermes-agent/venv/bin/hermes dashboard --host 0.0.0.0 --no-open --insecure
WorkingDirectory=/home/hermes/.hermes/hermes-agent
Environment="PATH=/home/hermes/.hermes/hermes-agent/venv/bin:/home/hermes/.hermes/node/bin:/home/hermes/.local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
Environment="VIRTUAL_ENV=/home/hermes/.hermes/hermes-agent/venv"
Environment="HERMES_HOME=/home/hermes/.hermes"
Restart=always
RestartSec=5
RestartMaxDelaySec=300
RestartSteps=5
KillMode=mixed
KillSignal=SIGTERM
TimeoutStopSec=30
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=default.target
```

### Workspace service (`~/.config/systemd/user/hermes-workspace.service`):
```ini
[Unit]
Description=Hermes Workspace - Web Command Center
After=network-online.target hermes-gateway.service
Wants=network-online.target hermes-gateway.service
StartLimitIntervalSec=0

[Service]
Type=simple
ExecStart=/home/hermes/hermes-workspace/start.sh
WorkingDirectory=/home/hermes/hermes-workspace
Environment="PATH=/home/hermes/.hermes/node/bin:/home/hermes/.hermes/hermes-agent/venv/bin:/home/hermes/.local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
Restart=always
RestartSec=5
RestartMaxDelaySec=300
RestartSteps=5
KillMode=mixed
KillSignal=SIGTERM
TimeoutStopSec=10
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=default.target
```

Enable and start:
```bash
systemctl --user daemon-reload
systemctl --user enable hermes-dashboard.service hermes-workspace.service
systemctl --user start hermes-dashboard.service hermes-workspace.service
```

## Step 6: Verify

```bash
# All three ports should be listening on 0.0.0.0
ss -tlnp | grep -E "3000|8642|9119"

# Health checks
curl http://127.0.0.1:8642/health       # Gateway
curl http://127.0.0.1:9119/api/auth/me   # Dashboard (should return anonymous, not 401)
curl -o /dev/null -w "%{http_code}" http://127.0.0.1:3000/  # Workspace (should be 200)

# Services should be enabled and running
systemctl --user list-units --type=service --state=running | grep hermes
```

Access the workspace at `http://<tailscale-ip>:3000` from any device on the tailnet. Log in with the `HERMES_PASSWORD` set in `.env`.

## Common Issues

| Symptom | Cause | Fix |
|---------|-------|-----|
| Gateway API not listening on :8642 | API_SERVER_KEY missing | Add API_SERVER_KEY to ~/.hermes/.env, restart gateway |
| Workspace bound to 127.0.0.1 not 0.0.0.0 | HOST not passed, .env not loaded | Use wrapper script or pass HOST=0.0.0.0 in systemd Environment |
| Workspace refuses to start: "HERMES_PASSWORD is unset" | .env not loaded | Use wrapper script with `source .env` |
| Dashboard auth/me returns 401 | routes.py not patched for insecure mode | Apply the patch in Step 2 |
| Workspace shows "Not Available" for features | Gateway API unreachable | Verify HERMES_API_URL uses Tailscale IP, not 127.0.0.1 |
| pnpm: command not found | Installed via npm -g but not on PATH | Add `~/.hermes/node/bin` to PATH |
