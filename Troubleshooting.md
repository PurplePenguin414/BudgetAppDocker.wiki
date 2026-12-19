# "Server not configured: APP_PASSWORD_HASH missing"
`.env` has no `APP_PASSWORD_HASH`, or the container didn't read it. Check the file is named `.env` (not `.env.example`) and in the same folder as `docker-compose.yml`, then run `docker compose up -d --build`.

# "Incorrect password"
The hash was probably cut off or changed while copying. A bcrypt hash is about 60 characters and starts with `$2a$` or `$2b$`. Generate a fresh one with `node hash-password.js "password"` and paste the whole line.

# Charts are blank, with "Chart is not defined" in the browser console
The chart library didn't load. The pages use the local file `public/vendor/chart.umd.js`. Make sure it exists, then hard-refresh.

# I updated the app, but pages look the same
Your browser cached the old script. Hard-refresh (Ctrl/Cmd+Shift+R). If you edited frontend files yourself, also change the `?v=` number in the `<script>` tags that load them.

# It won't start or keeps restarting
```bash
docker compose logs --tail 50
```
Common causes: a typo in `.env`, port already in use (change the host port in `docker-compose.yml`), or the `data/` folder not writable.

# I get logged out all the time
You changed `SESSION_SECRET`, you're switching between `http` and `https` or between hostnames, or you cleared cookies. Sessions last 30 days otherwise.

# Widget shows "Couldn't load"
Check that `WIDGET_URL` is your own domain over HTTPS, `WIDGET_KEY` matches `WIDGET_API_KEY` exactly, and `WIDGET_API_KEY` is set in `.env` and the container was restarted. A wrong key returns 401, a missing one returns 500 "Widget not configured".

# My numbers vanished after rebuilding
Check that `docker-compose.yml` still has `./data:/app/data` under `volumes`, and that you ran the command from the same folder as before. Running from a different folder creates a new, empty database there. See [[Backups and Updates]] for restoring.

# A category named "Other" appears twice
Income and expense categories are separate lists, so both can be called "Other". In the month-vs-month table they're now grouped under **Expenses** and **Income** headings.

Still stuck? Open an issue with your steps and the log output. Remove passwords, hashes, keys and personal numbers first. For security problems, don't open an issue. Follow the [Security Policy](../blob/main/SECURITY.md).
