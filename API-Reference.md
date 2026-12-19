# API Reference Information

Everything the web pages do goes through a JSON API, so you can script against it. All endpoints except the login/session ones and the widget ones need a logged-in session cookie.

```bash
# log in and keep the cookie
curl -c jar.txt -H 'Content-Type: application/json' \
  -d '{"password":"your-password"}' https://YOUR-DOMAIN/api/login

# use it
curl -b jar.txt https://YOUR-DOMAIN/api/month/2026/12
```

Request bodies are plain JSON. Months are 1 to 12.

## Auth
| Method | Path | Notes |
| --- | --- | --- |
| POST | `/api/login` | `{password}` |
| POST | `/api/logout` | |
| GET | `/api/session` | `{loggedIn}` |

## Entries and categories
| Method | Path | Notes |
| --- | --- | --- |
| GET | `/api/categories` | grouped as income and expense |
| POST | `/api/categories` | `{kind, name}` |
| PATCH | `/api/categories/:id/bucket` | `{bucket}`: needs, wants, savings, or null |
| GET | `/api/month/:year/:month` | entries for a month |
| POST | `/api/entry` | `{year, month, category_id, amount, note}` |
| DELETE | `/api/entry/:id` | |
| GET/POST | `/api/targets/:year/:month`, `/api/targets` | per-category budget targets |

## Reports
| Method | Path |
| --- | --- |
| GET | `/api/trends` |
| GET | `/api/averages` |
| GET | `/api/yearly/:year`, `/api/yearly-list` |
| GET | `/api/networth` |
| GET | `/api/goals-overview` |
| GET | `/api/export.json`, `/api/export.csv` |

## Debt
`GET/POST /api/debts`, `PATCH /api/debts/:id`, `GET /api/debts/balances/:year/:month`, `POST /api/debts/balance`, `GET /api/debts/trend`

## Dedicated account
`GET /api/dedicated/:year/:month`, `POST /api/dedicated/balance`, `POST /api/dedicated/deposit`, `DELETE /api/dedicated/deposit/:id`, `POST /api/dedicated/withdrawal`, `DELETE /api/dedicated/withdrawal/:id`, `GET /api/dedicated/trend`

## Savings
| Method | Path | Notes |
| --- | --- | --- |
| GET | `/api/savings/summary` | allocations are sorted by priority |
| POST | `/api/savings/allocations` | `{name, amount, target_amount, priority}` |
| PATCH | `/api/savings/allocations/:id` | any of `amount, name, target_amount, priority` |
| DELETE | `/api/savings/allocations/:id` | |
| POST | `/api/savings/withdrawal` | `{year, month, amount, note}` |
| DELETE | `/api/savings/withdrawal/:id` | |

## Retirement
`GET/POST /api/retirement/accounts`, `PATCH /api/retirement/accounts/:id`, `GET /api/retirement/balances/:year/:month`, `POST /api/retirement/balance`, `GET /api/retirement/trend`, `GET /api/retirement/contributions/:year/:month`, `POST /api/retirement/contribution`, `DELETE /api/retirement/contribution/:id`

## Bills
| Method | Path | Notes |
| --- | --- | --- |
| GET/POST | `/api/bills` | |
| PATCH | `/api/bills/:id` | edit |
| PATCH | `/api/bills/:id/charged` | mark charged |
| DELETE | `/api/bills/:id` | |

## Widgets
Authenticated by key instead of a session: `GET /api/widget/summary?key=...` and `GET /api/widget/averages?key=...`. See [[iOS Widgets]].

## Goals
`GET/POST /api/goals`
