# Budget Dashboard Wiki

A small, self-hosted, single-user budget dashboard. You log income and expenses each month, and it shows trends, averages, a 50/30/20 breakdown, debt and retirement balances, savings goals, and upcoming bills. It runs on Node.js and Express and keeps everything in one SQLite file you own.

## Start here

1. [[Getting Started]]: install it with Docker (or plain Node) in about 10 minutes
2. [[Configuration]]: the `.env` settings, and how to make a password hash
3. [[Using the Dashboard]]: what each page does
4. [[iOS Widgets]]: home screen widgets with Scriptable

## Running it

- [[Backups and Updates]]: keep your data safe, upgrade without losing it
- [[Running a Second Copy]]: for example, a separate business budget
- [[Troubleshooting]]
- [[API Reference]]: every endpoint, for scripting or integrations

## Good to know

- **One user, one password.** There are no accounts. Anyone with the password can see and change everything.
- **Your data stays with you.** It lives in `data/budget.db` on your own server. Nothing is sent anywhere.
- **Keep it private.** Run it behind HTTPS on a server you control. See the [Security Policy](../blob/main/SECURITY.md).
