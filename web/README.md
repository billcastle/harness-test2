# Expense tracker web app

React + Vite + TanStack Query + shadcn/ui (Tailwind v4, Radix, `radix-maia` preset; components live in `src/components/ui`, theme variables in `src/index.css`). Talks to `../server` through `/api` (Vite proxies it in development, so the session cookie stays same-origin).

## Run it locally (no Postgres needed)

Two terminals:

```bash
# 1) server on a local file-backed database (PGlite). Dev only. PIN defaults to 1234; set DEV_PIN=4821 to change it.
cd server && npm install && npm run dev:local

# 2) web app
cd web && npm install && npm run dev      # open http://localhost:5173
```

With a real Postgres instead, see `server/README.md` (use `ALLOWED_ORIGIN=http://localhost:5173` and `COOKIE_INSECURE_DEV=1`).

## Scripts

`npm run dev` · `npm test` (jsdom, no server needed) · `npm run typecheck` · `npm run build`. Details: [configuration reference](../docs/reference-configuration.md).

## What exists

- **Sign-in:** PIN screen and a session gate (an expired session returns to the PIN screen).
- **Overview** (one page): date range and month picker kept in the URL (and remembered when you visit another tab), total with a
  comparison to the previous period, summary numbers, key findings (including the top 10 purchases behind "Show more"),
  spending-by-category pie with a table view, a month-by-month stacked trends chart, and a recurring table with highlight cards.
- **Transactions** (below the summary): keyboard-first quick add, click-to-edit cells, an edit sheet (including type), delete with a
  5-second Undo, search by description or amount, a single-day filter, a category filter, paging, multi-select with batch delete
  and Undo, and a phone and tablet layout below 1024px.
- **Recurring**, **Import** (upload, review, confirm, undo) and **Categories** (colors, remembered merchants) pages.

Docs: [tutorial](../docs/tutorial-getting-started.md) · [how-to guides](../docs/README.md) · [architecture](../docs/explanation-architecture.md).
