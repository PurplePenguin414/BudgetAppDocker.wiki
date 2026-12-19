Your whole budget is one SQLite database in `data/`. Protect that folder.

# Backups

## 1. Built-in export (easy, works anywhere)

On the Dashboard, press **Export**.

- **OK** gives a CSV of entries, for spreadsheets.
- **Cancel** gives a full JSON backup of everything, including debts, targets and goals.

You can also download them directly while logged in: `/api/export.json` and `/api/export.csv`.

## 2. Copy the database (recommended, automated)

The database runs in WAL mode, so recent changes can sit in `budget.db-wal` and `budget.db-shm` next to `budget.db`. **Copying only `budget.db` while the app runs can give you a stale or incomplete backup.** Use one of these:

Stop the app, copy the whole folder, start it again:

```bash
docker compose stop
cp -a data /path/to/backups/data-$(date +%F)
docker compose start
```

Or take a consistent snapshot while it runs (needs `sqlite3`):

```bash
sqlite3 data/budget.db ".backup '/path/to/backups/budget-$(date +%F).db'"
```

Put a nightly `.backup` in cron, keep several days of copies, and store at least one off the server.

## 3. Test a restore

Now and then, copy a backup into a throwaway folder and start a second copy from it (see [[Running a Second Copy]]) to confirm the backup really works.

# Restoring

```bash
docker compose down
cp /path/to/backups/budget-YYYY-MM-DD.db data/budget.db
rm -f data/budget.db-wal data/budget.db-shm    # stale journal files from the old DB
docker compose up -d
```

If you restore a full copy of the `data/` folder, restore all three files together instead.

# Updating

```bash
git pull
docker compose up -d --build
```

- Database changes (new columns and so on) are applied automatically on startup. Existing data is kept.
- Back up before you update.
- If a page looks unchanged after an update, hard-refresh (Ctrl/Cmd+Shift+R). The page files load with a `?v=` version tag, and an edited file that keeps the old tag can be served from your browser cache.
