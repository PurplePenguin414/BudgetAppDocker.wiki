# How to Set Up iOS Widgets

The `ios-widget/` folder has Home Screen widgets for iPhone, built on the free [Scriptable](https://scriptable.app) app.

| Script | Shows |
| --- | --- |
| `BudgetWidget.js` | This month's spending summary. Works in small, medium and large sizes. |
| `AvgBudgetWidget.js` | Average monthly income, expenses and net, plus top categories. Medium size. |
| `AvgBudget.js` | The same average view, laid out for the large size. |

## Setup

1. In `.env`, set `WIDGET_API_KEY` to a long random value (`openssl rand -hex 24`) and restart the app.
2. Install Scriptable, create a new script, and paste in one of the scripts above.
3. Edit the two constants at the top:
   - `WIDGET_URL`: **change this to your own domain.** The checked-in scripts may point at the author's server. Use `https://YOUR-DOMAIN/api/widget/summary` (or `/api/widget/averages`).
   - `WIDGET_KEY`: your `WIDGET_API_KEY`.
4. Tap the wrench icon to run it once and check it works.
5. On the Home Screen, long-press, tap **+**, search "Scriptable", pick a size, and add it.
6. Long-press the widget, choose **Edit Widget**, and set **Script** to the script's name.

iOS decides when to refresh widgets, usually every 15 to 60 minutes. Tapping a widget opens the dashboard.

## Security notes

- The widget sends the key in the URL (`?key=...`), because a widget can't hold a browser session. Use HTTPS only, and treat the key like a password.
- To revoke a widget, change `WIDGET_API_KEY` and restart. To turn the endpoints off completely, leave it empty.
- Don't paste your key into screenshots or public issues.
