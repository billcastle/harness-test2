# Expense tracker

A personal expense tracker for one person. Add expenses by hand, import BPI, GCash and Maribank statement PDFs, and see where
the money went: a monthly overview, key findings, spending by category and over time, and subscriptions that count by themselves.
Amounts are in Philippine pesos and "today" is Asia/Manila time. A 4-digit PIN guards everything.

## What it does

- **Overview** for any month, year, all time or custom range: total, comparison with the previous period, average per day, typical
  expense, your top 10 purchases, busiest day, small purchases that add up, refunds and uncategorized spending.
- **Charts:** spending by category (pie, or as a table) and a month-by-month stacked chart (6 or 12 months).
- **Transactions:** keyboard-first quick add, edit in place, search by description or amount, filter by day or category, select
  several and delete with Undo. Works on phones and tablets.
- **Import:** upload a statement PDF, review a preview with suggested categories, and nothing is saved until you confirm.
  Duplicates are flagged; refunds that cancel a purchase are left out.
- **Categories** with colors, and remembered merchants so imports fill themselves in.
- **Recurring expenses:** subscriptions and bills that count every month without being typed. A monthly cleanup job on Vercel
  can find repeating charges and file them for you.

## Quick start

You need Node.js 22 or newer. In two terminals:

```bash
cd server && npm install && npm run dev:local     # API + local database, PIN 1234
cd web    && npm install && npm run dev           # open http://localhost:5173
```

Follow the [tutorial](docs/tutorial-getting-started.md) for a guided first run.

## Documentation

Start at the [documentation index](docs/README.md). Highlights:

| | |
|---|---|
| Learn | [Getting started tutorial](docs/tutorial-getting-started.md) |
| Do | [Import a statement](docs/howto-import-a-statement.md) · [Categories and recurring](docs/howto-organise-categories-and-recurring.md) · [Search, filter, delete](docs/howto-search-filter-and-delete.md) |
| Look up | [HTTP API](docs/reference-api.md) · [Configuration](docs/reference-configuration.md) · [Import rules](docs/reference-import-and-categorising.md) |
| Understand | [Architecture](docs/explanation-architecture.md) · [Recurring and the monthly cleanup](docs/explanation-recurring-and-monthly-cleanup.md) |

## Deploy

Free option: Vercel for the app and Neon for Postgres. Read the [owner checklist](deploy/DEPLOY-CHECKLIST.md) (accounts, secrets,
PIN, subdomain) and [deploy/VERCEL.md](deploy/VERCEL.md). To run on your own server with Docker, see [deploy/README.md](deploy/README.md).
The deployment has been checked locally and in tests but not yet run on Vercel; the checklist lists what to watch on the first deploy.

## Project layout

| Path | What is there |
|---|---|
| `web/` | React app (Vite, TanStack Query, shadcn/ui, Tailwind). See [web/README.md](web/README.md) |
| `server/` | Fastify API, statement parsers, migrations, monthly cleanup. See [server/README.md](server/README.md) |
| `deploy/` | Vercel build script, Docker files, backups, deploy guides |
| `docs/` | Documentation and the original [design doc](docs/designs/expense-tracker.md) |
| `statements/` | Your private bank PDFs (git-ignored; never commit them) |

## Tests

```bash
cd server && npm test    # API, parsers and cleanup, on PGlite (no database needed)
cd web    && npm test    # components and pages, in jsdom (no server needed)
```

Both packages also have `npm run typecheck`.
