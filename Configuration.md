# How to Set Up The Configuration

All settings are environment variables, read from `.env` (copy `.env.example` to start).

| Variable | Required | What it does |
| --- | --- | --- |
| `APP_PASSWORD_HASH` | Yes | bcrypt hash of your login password. Without it, login returns "Server not configured". |
| `SESSION_SECRET` | **Yes, in practice** | Signs your session cookie. If missing, the app falls back to a **publicly known** development secret. Always set your own. |
| `PORT` | No | Port inside the container or process. Default `3000`. |
| `WIDGET_API_KEY` | No | Key for the iOS widget endpoints. Leave empty to disable them. |

## Make a password hash

```bash
node hash-password.js "your actual password"
```

Copy the whole printed hash (it starts with `$2a$` or `$2b$`) into `.env`:

```
APP_PASSWORD_HASH=$2a$10$....
```

To change your password later, generate a new hash, replace the line, and restart.

## Make random secrets

```bash
openssl rand -hex 32    # SESSION_SECRET
openssl rand -hex 24    # WIDGET_API_KEY
```

## Sessions

A login lasts 30 days in that browser. Changing `SESSION_SECRET` logs everyone out.

## Files and ports

| Thing | Where |
| --- | --- |
| Database | `data/budget.db` (SQLite, WAL mode), mounted from the host by `docker-compose.yml` |
| Published port | `127.0.0.1:3011` -> container `3000` (edit `docker-compose.yml` to change it) |
| Frontend | static files in `public/` |

Never commit `.env` or anything in `data/`. Both are in `.gitignore`.

## Restart after changes

```bash
docker compose up -d --build
```

`.env` is read at start, so a restart is needed after editing it.
