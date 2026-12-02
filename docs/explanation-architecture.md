# How the app fits together, and why

A personal expense tracker for one person: add expenses by hand, import bank statement PDFs, and see where the money went.
This page explains the shape of the system and the choices behind it. For exact endpoints and settings, use the references:
[API](reference-api.md) and [configuration](reference-configuration.md).

## The pieces

```
 browser                      Vercel (or a VPS)                       database
┌────────────────┐  /api   ┌────────────────────────┐  SQL   ┌──────────────────┐
│ React app      │ ──────▶ │ Fastify API            │ ─────▶ │ Postgres         │
│ (static files) │         │  auth ▸ routes ▸ repos │        │ (Neon, or Docker)│
└────────────────┘         │  import worker (PDF)   │        └──────────────────┘
                           │  monthly cleanup       │
                           └────────────────────────┘
 local development: the same API on PGlite (Postgres compiled to WASM) in a folder
```

| Part | Where | Notes |
|---|---|---|
| Web app | `web/` | React, Vite, TanStack Query for server data, shadcn/ui components on Tailwind. Filters and the date range live in the URL |
| API | `server/src` | Fastify. Routes are in `app.ts`; each area has a `repo/` module that owns its SQL |
| Statement parsers | `server/src/import` | Run in a worker thread with a time and memory limit, so a bad PDF cannot take the API down |
| Database | `server/db/migrations` | Numbered SQL files applied by a tiny in-repo runner |
| Deploy | `deploy/`, `vercel.json` | Vercel + Neon (free), or Docker with Caddy and Postgres |

## Decisions worth knowing

### Money is whole centavos

Every amount is an integer number of centavos, in the database, in API responses and in the web app's arithmetic. Floating point
cannot represent ₱0.10 exactly, and a total that is off by a centavo is the kind of bug nobody trusts. Requests accept pesos as
text (`"250.50"`) and the server converts with string and bigint maths, never floats. The cost: every display goes through one
formatter, and a field named `amountCentavos` must never be shown raw.

### "Today" is Manila, not the server

The server is probably on UTC. At 7am in Manila it is still yesterday in UTC, so "this month" would roll over eight hours
late. All date maths (default ranges, "today", month boundaries) uses `Asia/Manila`, and transaction dates are plain calendar
dates, not timestamps, so a purchase never shifts a day when the clock zone changes.

### What counts as spending

Only `expense` and `refund` rows count, and a refund subtracts. Income, transfers between your own accounts and ignored rows are
stored but excluded, so a salary or a time-deposit placement cannot inflate the picture. Recurring bills are a separate list that
is added on top (see [recurring expenses and the monthly cleanup](explanation-recurring-and-monthly-cleanup.md)).

### Deleting is a two-step

A delete only marks the row. That gives you an **Undo** toast without any special machinery, and a batch delete uses the same
mark. A sweep removes marked rows for good after 24 hours. Undoing an *import* is different on purpose: it deletes the rows of that
import permanently, because the point is to take a bad import back out completely.

### Imports show a preview and save nothing until you confirm

Statements are messy: transfers to yourself, interest, refunds, duplicates from overlapping files. Instead of guessing silently,
the parser proposes a kind and a category for every row and you correct them first. Confirming saves the batch in one database
transaction, so it is all or nothing, and the batch id makes a double click harmless.

### The date range lives in the URL

The Overview's range, search, category and day filter are query parameters, so a view can be bookmarked, reloaded or sent to
yourself, and the browser's back button works. The app also remembers the range while you visit another tab and return.

## Signing in

There is one user and one 4-digit PIN. A PIN has only 10,000 possibilities, so the protection is not the PIN itself but the lockout
that wraps it.

```
PIN typed ─▶ reserve an attempt (counted BEFORE comparing) ─▶ compare ─▶ session cookie
              │ blocked? answer 429 and never compare
```

- **Counted first.** The attempt is recorded before the PIN is compared, so parallel guesses cannot sneak past the counter.
- **Per IP:** 5 failures, then blocks of 1, 5, 15 and 60 minutes. **Across all IPs:** at most 30 failures an hour; while that cap
  is active even the right PIN is refused, which stops a botnet from spreading guesses over many addresses.
- **In Postgres,** not in memory, so a restart or a new serverless instance cannot reset a lockout.
- **Default deny.** Every route needs a session unless it is explicitly marked public, and a test fails if a new route is not
  protected. Only login and health are public.
- **Sessions** are random tokens stored only as hashes, in an `httpOnly`, `SameSite=Strict`, `__Host-` cookie that lasts 30 days
  and renews as you use it.
- **Changes need the right origin.** `POST`, `PATCH` and `DELETE` are refused unless the `Origin` header matches `ALLOWED_ORIGIN`,
  which blocks other websites from acting on your behalf.

The trade-off is convenience: a forgotten PIN needs shell access (`npm run reset-pin`), which also clears every lockout and
signs everything out.

## One database engine, two drivers

Production uses `pg` against Postgres. Tests and `npm run dev:local` use PGlite, real Postgres compiled to WebAssembly, running
the same migration files. That gives fast tests with no database to install and no mock to drift from the real thing. The cost is
that a few things are checked on real Postgres only by hand (see "Known gaps" in [server/README.md](../server/README.md)).
Every query returns dates and big numbers as text so both drivers hand back identical shapes.

## What it deliberately does not do

- No multiple users, sharing or roles. One PIN guards everything.
- No bank connections. Data enters by hand or from PDFs you upload.
- No budgets, currencies other than PHP, or forecasting. Recurring bills are never projected into future months.
