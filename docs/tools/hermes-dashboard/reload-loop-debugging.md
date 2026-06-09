# Dashboard Reload Loop: JS Trigger Analysis

Two `window.location.reload()` calls exist in the SPA bundle. This documents
both so future sessions can identify which one is firing from the console
message.

---

## Trigger 1: Token auth reload (`sessionStorage`-gated)

Location: inside the API `fetch()` wrapper. Fires on HTTP 401 in `--insecure` mode.

```javascript
const r = await fetch(`${Wb}${e}`, {...t, headers: i, credentials: "include"});

if (r.status === 401) {
    let o = {};
    try { o = await r.clone().json() } catch {}

    // OAuth redirect path (gated mode)
    if ((o.error === "unauthenticated" || o.error === "session_expired") && o.login_url) {
        try {
            sessionStorage.setItem("hermes.lastLocation", window.location.pathname + window.location.search);
        } catch {}
        return window.location.assign(o.login_url), new Promise(() => {})
    }

    // --insecure mode: one-shot sessionStorage-gated reload
    if (!window.__HERMES_AUTH_REQUIRED__) {
        let l = !1;
        try { l = sessionStorage.getItem("hermes.tokenReloadAttempted") === "1" } catch {}
        if (!l) {
            try { sessionStorage.setItem("hermes.tokenReloadAttempted", "1") } catch {}
            return window.location.reload(), new Promise(() => {})
        }
    }
}

// On success, clear the reload flag
if (r.ok) try { sessionStorage.removeItem("hermes.tokenReloadAttempted") } catch {}
```

**When it loops:** if `sessionStorage` is unavailable (private browsing mode,
browser privacy settings, or storage quota exceeded), the guard flag can never
be set. Every 401 triggers a reload that arrives at the same failing state.

**Console clues:** No distinct `console.error` before this reload — it fires
directly. You'll see the page reload with no error logged first. Check the
Network tab for a 401 response just before the reload.

**Why 401 in `--insecure` mode?** Three known causes, in order of likelihood:

1. **`/api/auth/me` has its own auth gate (SERVER-SIDE BUG)** — The auth routes
   at `hermes_cli/dashboard_auth/routes.py` check `request.state.session`, which
   is only set by the OAuth cookie middleware (`gated_auth_middleware`). In
   `--insecure` mode the OAuth gate never runs, so `request.state.session` is
   always `None`, and `/api/auth/me` unconditionally returns 401. The main
   `auth_middleware` at `web_server.py` is correctly bypassing auth, but this
   endpoint has its own independent check. **Fix:** patch `api_auth_me` in
   `routes.py` to return an anonymous identity when `app.state.auth_required`
   is False. See the code block below.

2. **Stale session token in browser** — The server restarted, generated a new
   `_SESSION_TOKEN` (fresh on every process start via `secrets.token_urlsafe(32)`),
   but the browser holds an old HTML page with the old token injected. Hard-refresh
   forces a fresh HTML fetch with the current token.

3. **`sessionStorage` unavailable** — If the browser blocks or restricts
   `sessionStorage` (private browsing, privacy settings), the one-shot reload
   guard can never be set, turning a single reload into an infinite loop.

**Fix for cause #1** (`routes.py` around line 407):
```python
@router.get("/api/auth/me", name="auth_me")
async def api_auth_me(request: Request):
    auth_required = getattr(request.app.state, "auth_required", False)
    sess = getattr(request.state, "session", None)
    if sess is None:
        if not auth_required:
            # Insecure mode — return anonymous identity
            return {
                "user_id": "anonymous",
                "email": "",
                "display_name": "Anonymous (insecure)",
                "org_id": "",
                "provider": "none",
                "expires_at": None,
            }
        raise HTTPException(status_code=401, detail="Unauthorized")
    return { ... }
```

**Verification after fix:**
```bash
curl -s -w "\nHTTP %{http_code}" http://127.0.0.1:9119/api/auth/me
# Expected: {"user_id":"anonymous",...}  HTTP 200
# Before fix: {"detail":"Unauthorized"}  HTTP 401
```

---

## Trigger 2: Lazy route module load failure

Location: React Router lazy route loader. Fires when a dynamic `import()`
fails.

```javascript
async function AL(e, t) {
    if (e.id in t) return t[e.id];
    try {
        let i = await import(e.module);
        return t[e.id] = i, i
    } catch (i) {
        console.error(`Error loading route module \`${e.module}\`, reloading page...`);
        console.error(i);
        window.__reactRouterContext && window.__reactRouterContext.isSpaMode;
        window.location.reload();
        return new Promise(() => {})
    }
}
```

**Console clue:** Look for `Error loading route module '...', reloading page...`
in the console — this is the exact message before the reload.

**When it fires:** If a lazy-loaded route's JS chunk is missing (404), fails
to parse, or the network drops the request. In single-bundle builds (the
default for Hermes Dashboard) this is rare — all routes are inlined. It can
fire if the browser's cache is corrupted or a CDN/proxy strips the response.

---

## Diagnostic Checklist

1. **Server-side first:**
   ```bash
   curl -s -o /dev/null -w "%{http_code}" http://127.0.0.1:9119/api/sessions?limit=1
   ```
   If not 200, the problem is on the server — check the auth middleware and
   `--insecure` flag.

2. **Browser cache:** Hard-refresh (Ctrl+Shift+R). If the dashboard works
   after this, it was a stale token from a server restart.

3. **Console messages:** Open DevTools BEFORE the reload (or check
   "Preserve log" in Console settings). Look for:
   - `Error loading route module` → Trigger 2 (lazy route load failure)
   - No error, just reload → Trigger 1 (token auth reload, likely stale token)

4. **Network tab:** Look for the last API response before reload — was it 401?
   If yes and you're in `--insecure` mode, the token is stale.

5. **Incognito test:** Open the dashboard in an incognito window. If it works,
   the regular browser has stale cache/`sessionStorage` state.
