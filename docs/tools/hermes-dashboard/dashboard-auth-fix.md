# Dashboard Auth Middleware Fix

## Problem

When running `hermes dashboard --host 0.0.0.0 --insecure`, accessing the dashboard from a remote machine causes an infinite reload loop. The page loads HTML correctly, but API calls (`/api/sessions`, `/api/cron/jobs`, etc.) return 401, triggering the SPA's stale-token reload guard.

## Root Cause

In `hermes_cli/web_server.py`, the `auth_middleware` function:

```python
async def auth_middleware(request: Request, call_next):
    if getattr(request.app.state, "auth_required", False):
        return await call_next(request)  # Gated mode: skip token check
    path = request.url.path
    if path.startswith("/api/") and path not in _PUBLIC_API_PATHS:
        if not _has_valid_session_token(request):
            return JSONResponse(status_code=401, ...)
    return await call_next(request)
```

When `auth_required=False` (which is the case with `--insecure`), the middleware STILL checks the session token. Only when `auth_required=True` (gated OAuth mode) does it skip the token check. This means `--insecure` mode actually has MORE auth checks than gated mode for non-public endpoints.

The SPA has a reload-on-401 guard that sets `sessionStorage.setItem("hermes.tokenReloadAttempted", "1")` before reloading. If sessionStorage is unavailable (private browsing, privacy-focused browsers, some extensions), the guard never activates → infinite reload loop.

## Fix

### File: `hermes_cli/web_server.py`

**Patch 1 — Store `allow_public` on app.state (in `start_server()`):**

```diff
     app.state.auth_required = should_require_auth(host, allow_public)
+    app.state.allow_public = allow_public
```

**Patch 2 — Skip token checks in `auth_middleware()`:**

```diff
     if getattr(request.app.state, "auth_required", False):
         return await call_next(request)
+    # --insecure mode: skip all auth
+    if getattr(request.app.state, "allow_public", False):
+        return await call_next(request)
     path = request.url.path
```

## Verification

After applying patches and restarting:

```bash
# Should all return 200 without any auth header
curl -s -o /dev/null -w "%{http_code}" http://127.0.0.1:9119/api/sessions?limit=1
curl -s -o /dev/null -w "%{http_code}" http://127.0.0.1:9119/api/cron/jobs
curl -s -o /dev/null -w "%{http_code}" http://127.0.0.1:9119/api/config
```
