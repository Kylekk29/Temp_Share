**English** | [简体中文](README.zh-CN.md)

# Temp Share

Drop a folder, an HTML file, or a `.zip` on it → get a public URL. Links can expire, can be
password-locked, and can be **one-time** (they destroy themselves after the first visit).

Built to answer one need: *"I want to hand someone a folder right now, without setting up hosting."*

```
$ tshare ./hkdse-notes chemistry-rev --days 0
https://temp.example.com/chemistry-rev/
  1 files · 135672 bytes · never expires
```

---

## Features

| | |
|---|---|
| **Publish** | a directory, a single file, or a `.zip` (auto-extracted; a lone top-level folder inside the zip is flattened) |
| **Give it a name** | `temp.example.com/<slug>/`, your choice of slug |
| **Expiry** | default 7 days, any number of days, or `0` = never |
| **One-time links** | served once, then deleted from disk; later hits 404 |
| **Passwords** | optional per-link password (`sha256` + per-share salt) |
| **Visitor log** | per share: IP, coarse device label, path, timestamp, unique-IP count |
| **Static hosting rules** | a single `.html` in a share is served at `/<slug>/`; a folder without `index.html` gets a generated file listing |
| **Auto-cleanup** | a 15-second sweeper deletes expired and burned shares, and their files |
| **Two front doors** | a control panel (password + optional TOTP 2FA) and a `tshare` CLI |
| **One-click download** | any share can be pulled down as a zip straight from the panel |
| **Admin settings** | change password, enable/disable 2FA, sign out everywhere |
| **Self-hosted fonts** | Lato + JetBrains Mono ship in `static/fonts/` — no CDN, works offline |

## UI design system ("Flat Design Corporativo")

The panel, the login screen and the public share pages share one flat corporate language.
Everything lives in `static/style.css` — change it there, never inline.

| Token | Value |
|---|---|
| Primary / accent | Corporate Blue `#007BFF` |
| Surface (dark chrome) | Dark Grey `#343A40` |
| Page background | Light Grey `#F8F9FA` |
| Semantic | green `#28A745` · amber `#FFC107` · red `#DC3545` · cyan `#17A2B8` |
| Corner radius | `4px` everywhere (sharp corners by design) |
| Type | Lato 400/700/900, JetBrains Mono for metadata |
| Elevation | flat; never heavier than `0 2px 8px rgba(0,0,0,.08)` |
| Motion | transform + opacity only; `prefers-reduced-motion` respected |
| z-index | nav `100` · overlay `200` · modal `300` · toast `500` |

Rules: solid colours only (no decorative gradients), no emoji in the UI — inline SVG icons only,
no pure black, no 3-equal-column feature rows. The seed tokens (CSS variables) are declared once in
`:root` and referenced everywhere else.

## Quick start (local, 60 seconds)

```bash
git clone <repo> && cd Temp_Share
python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
python server.py --set-admin-password  # configure a unique admin password (14+ characters)
PORT=19011 python server.py
# → http://127.0.0.1:19011
```

There is no built-in or default admin password. The first command prompts for a password and
stores only a `scrypt` hash in `./data/.admin-password` (mode 600), plus a format marker in
`./data/.admin-password-version`. After upgrading from an earlier release, legacy root-level
credentials are copied into `data/`; the old hash is
intentionally rejected until you run this command once to choose a fresh password. Run it as
the service account before starting the app; use it again to rotate an existing password.
A separate `./data/.api-token` is generated for the `tshare` CLI and automation.

## Publish something

```bash
./tshare ./my-site                       # folder  → slug "my-site", 7 days
./tshare index.html demo                 # one file → slug "demo"
./tshare ./bundle.zip site   --days 3    # zip is extracted
./tshare ./secret  drop     --days 0 --once --pw hunter2
./tshare --list                          # what's live, who opened it
./tshare --del drop                      # remove it now
```

`tshare` is a thin wrapper over the HTTP API, so anything it does you can do with `curl`:

```bash
TOKEN=$(cat data/.api-token)
curl -X POST localhost:19011/api/shares \
  -H "X-Token: $TOKEN" \
  -F slug=demo -F days=7 -F local_path=/abs/path/to/folder
```

## How it works

```
            https://temp.example.com/<slug>/…
                        │
                  ┌─────▼──────┐
                  │   nginx    │  TLS · body limit · X-Forwarded-For
                  └─────┬──────┘
                        │ 127.0.0.1:19011
                  ┌─────▼──────┐
                  │  FastAPI   │  auth · publish · serve · expire
                  └─────┬──────┘
                        │
        data/shares.json │ storage/<slug>/…
```

The app binds to loopback only. nginx terminates TLS and forwards the visitor IP, which is what
makes the per-share visitor log possible. Nothing is exposed except through nginx.

### One-time link semantics

The subtle part. A "single use" link that dies on the *first byte* would break every page that
loads its own CSS, JS, or images. So:

| Step | Result |
|---|---|
| first navigation request | served; `burn_at = now + 30s` |
| sub-resources of that page | served inside the grace window |
| sweeper (every 15s) | `burn_at` passed → files + metadata deleted |
| anything later | `404` |

Only **navigation** requests consume the link: `Sec-Fetch-Dest` is checked first, with an `Accept`
fallback, and anything unidentifiable (curl, bots, API clients) is treated as a visit — it fails
safe toward burning rather than leaking a file forever.

### Expiry, honestly

Expiry is enforced by a sweeper, not a filesystem TTL, so a share can outlive its deadline by up
to one sweep interval (15s) if nobody requests it. That is deliberate: a failed sweep never takes
the service down, and the deadline is still checked on every read path (`is_expired` / `is_burned`),
so an expired link never serves content even before the sweeper runs.

## HTTP API

Admin routes need `X-Token: <token>` or the panel cookie.

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/healthz` | liveness + `shares` + `sweeper` state (no auth) |
| `POST` | `/api/login` | form `password` + optional `code` (TOTP); sets the session cookie |
| `POST` | `/api/logout` | end this session |
| `GET` | `/api/session` | is this browser signed in? is 2FA on? |
| `POST` | `/api/password` | form `current`, `new` (minimum 14 characters) |
| `POST` | `/api/2fa/setup` | mint a TOTP secret (`otpauth://` URL) |
| `POST` | `/api/2fa/enable` | form `secret`, `code` — verifies then switches 2FA on |
| `POST` | `/api/2fa/disable` | switch 2FA off |
| `GET` | `/api/shares/{slug}/download` | zip the share (or the single file) |
| `GET` | `/api/shares` | list shares, visitors, storage used |
| `POST` | `/api/shares` | publish (`slug?`, `title?`, `days`, `password?`, `once?`, `local_path?` **or** `file`) |
| `DELETE` | `/api/shares/{slug}` | delete the share **and its files** |
| `POST` | `/api/shares/{slug}/extend` | form `days`; push the deadline out |
| `POST` | `/api/sweep` | run cleanup now |
| `GET` | `/{slug}/{path}` | public: serve a share (password-gated when set) |

`POST /api/shares` accepts either `local_path` (server-side path, used by the CLI) or a multipart
`file` upload (used by the panel). `local_path` is authenticated, not remote input.

## Security

- **Path traversal** is blocked with component-aware path containment checks, including sibling
  directory names that share a textual prefix.
- **Zip-slip and symlink entries** are rejected before extraction. ZIP uploads are also capped by
  expanded size (`MAX_EXTRACTED_MB`, default 2048) and entry count (`MAX_ZIP_FILES`, default 10000)
  to reduce archive-bomb risk.
- **Admin password** has no default or automatic fallback. Configure it with
  `python server.py --set-admin-password`; passwords must be at least 14 characters and are stored
  as `scrypt(password, per-install salt)`.
- **Login attempts** are rate-limited to 5 failures per 5 minutes, followed by a 15-minute
  per-process lockout. This in-memory limiter is intended for the single-process deployment;
  use an external shared limiter if running multiple workers or replicas.
- **Sessions** are random 32-byte ids in `data/sessions.json` with a 30-day expiry, sent as an
  HttpOnly cookie. The cookie is marked Secure when the request is forwarded as HTTPS. Password
  rotation invalidates all browser sessions.
- **2FA (optional)** is standards-compliant TOTP (RFC 6238, SHA-1, 6 digits, 30s) verified against
  the RFC test vectors, with one step of clock-drift tolerance. Stdlib only — no extra dependency.
- The `tshare` CLI authenticates with `.api-token` (mode 600), so automation never needs the password.
- Uploads are capped (`MAX_UPLOAD_MB`, default 800).

Known limits, stated plainly: the login limiter is in-memory and resets on process restart; it is
not shared across multiple workers. The visitor log trusts forwarded IP headers, so keep the
service bound to loopback behind your own nginx, which must overwrite `X-Real-IP` and
`X-Forwarded-For`. No per-share bandwidth accounting is provided.
 
## Configuration

| Env var | Default | Meaning |
|---|---|---|
| `PORT` | `19011` | listen port (loopback) |
| `MAX_UPLOAD_MB` | `800` | per-upload cap |
| `ONCE_GRACE_SECONDS` | `30` | how long a one-time link keeps serving assets |
| `MAX_EXTRACTED_MB` | `2048` | maximum expanded size of one ZIP |
| `MAX_ZIP_FILES` | `10000` | maximum ZIP entries |
| `LOGIN_MAX_ATTEMPTS` | `5` | failed logins allowed per window |
| `LOGIN_WINDOW_SECONDS` | `300` | login failure window |
| `LOGIN_LOCKOUT_SECONDS` | `900` | lockout duration after too many failures |

## Tests

```bash
pip install -r requirements-dev.txt
pytest -q
```

54 tests, no network needed. Covers storage helpers, expiry/burn logic, one-time semantics,
navigation-vs-asset classification, password hashing + change flow, login lockout, missing-password
fail-closed behavior, secure cookies, TOTP (against the RFC vectors), traversal guards, zip-slip,
ZIP expansion limits, downloads, and the visitor log.

## Deploy (systemd + nginx)

```bash
sudo cp deploy/temp-share.service /etc/systemd/system/
sudo systemctl daemon-reload && sudo systemctl enable --now temp-share

sudo cp deploy/nginx.conf /etc/nginx/sites-available/temp-share
sudo ln -s /etc/nginx/sites-available/temp-share /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx
```

Point a DNS `A` record at the box and drop your certificate paths into the nginx file.
Both templates live in [`deploy/`](deploy/).

## Lessons baked into the code

1. **A single-file share must open the document at `/<slug>/`.** The first version showed a
   one-item file listing instead — a listing is a failure for a "throw a file at it" tool.
2. **A background task needs a strong reference and a heartbeat.** The sweeper was
   `asyncio.create_task(loop())` with no reference held; asyncio keeps only a weak one, so it
   could be garbage-collected and expire nothing while `/healthz` still said "ok". It now lives in
   a module global, logs every prune, and reports itself in `/healthz`.

## License

MIT — see [LICENSE](LICENSE).
