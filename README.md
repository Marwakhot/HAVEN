# Haven

A household money dashboard. It shows accounts, bills, spending, debts, investments and goals in one place, with live market prices and a weekly risk report. The front end is a single static page and the backend runs on Supabase.

**Live demo:** https://haven-dashboard-iota.vercel.app/ (click **Try the demo** for read-only access to sample data)

## Stack

- **Front end:** `dashboard/index.html`, plain HTML/JS with supabase-js. Deployed on Vercel.
- **Backend:** Supabase (Postgres with row level security, Auth, `pg_cron`).
- **Market data:** the `market` edge function pulls prices from Finnhub and monthly history from Twelve Data.

## Repo layout

| Path | What it is |
|---|---|
| `dashboard/index.html` | The dashboard |
| `setup.sql` | Full database setup for a fresh project |
| `upgrade-1.sql`, `upgrade-3.sql` | Upgrades for databases created by an older `setup.sql` |
| `supabase/functions/market/` | Edge function for prices, FX and net-worth snapshots |
| `supabase/migrations/`, `supabase/tests/` | Migrations and database tests (`supabase test db`) |

## Features

- **Overview:** accounts, bills, income, spending, subscriptions, debts and claims.
- **Investments:** holdings valued as units × live Finnhub price × USD/AED, plus a 1-year return and a 12-month value chart.
- **Market pulse:** Buy / Hold / Sell from Finnhub recommendation trends (ETFs usually have none).
- **Net worth and cash flow:** daily snapshots and monthly totals.
- **Briefing and alerts:** missing claim documents, bills due in the next 7 days, flagged subscriptions, holdings over your guideline.
- **Goals and a 30-day plan**, with progress tracking.
- **Scenario lab:** models changes such as cutting subscriptions or paying down debt. Starting assumptions come from the `households` row.
- **Foresight:** a weekly risk report, generated every Monday. It flags bills larger than the account they come from, spending above income, a thin emergency fund, high-rate debt, concentrated holdings, flagged subscriptions, overdue claim documents, goals that are behind, falling net worth, and holdings with no live price. Each risk comes with its cause, its consequence, its severity and a fix. The analysis is deterministic and runs inside the database, so no data is sent to a third party.

## Security

- Row level security on every table. Nothing is readable without signing in.
- Owner, member and viewer roles per household. Sign-up is invite-only.
- Least-privilege column grants. Prices, activity and goal progress can't be written from a browser.
- API keys stay server-side in the edge function.
- Stored text is checked for markup, and an append-only audit log records every change.
- supabase-js is pinned with a subresource-integrity hash, and a Content-Security-Policy limits connections to Supabase.

## Setup

1. **Database:** in the Supabase SQL Editor, run `setup.sql` on a fresh project.
2. **Edge function:** deploy `supabase/functions/market/index.ts` as `market` with Verify JWT off. Add these secrets:
   - `FINNHUB_API_KEY`
   - `TWELVEDATA_API_KEY`
   - `CRON_SECRET`, a long random string
   - `ALLOWED_ORIGINS` (optional), your site's URL
3. **Price refresh:** run this to refresh prices every 15 minutes:
   ```sql
   select private.schedule_market_refresh('https://<ref>.supabase.co/functions/v1/market', '<CRON_SECRET>');
   ```
4. **Front end:** put your Project URL and publishable key in `HAVEN_CONFIG` in `dashboard/index.html`. Never use the service_role key. Then deploy the `dashboard` folder as a static site.
5. **Auth:** turn off public sign-ups, set the Site URL, and replace or delete the seeded demo users.
