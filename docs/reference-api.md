# HTTP API reference

Every route lives under `/api`. All of them need a signed-in session cookie except `POST /api/login` and `GET /api/health`.
Responses are JSON and are never cached (`cache-control: no-store`). Errors look like `{ "error": "message" }`
(some add `code` or `retryAfterSeconds`).

Related: [how to import a statement](howto-import-a-statement.md) · [configuration](reference-configuration.md) ·
[how the pieces fit together](explanation-architecture.md)

## Conventions

| Thing | Rule |
|---|---|
| Money in responses | Integer **centavos** (`25050` is ₱250.50), field names end in `Centavos` |
| Money in requests | A string or number in pesos: `"250"`, `"250.5"`, `"250.50"`, `"1,250.50"`. No symbols, at most 2 decimals, more than zero, at most 90 billion pesos |
| Dates | `YYYY-MM-DD`, real calendar dates. "Today" and "this month" are computed in **Asia/Manila** |
| Changes need an origin | `POST`, `PATCH` and `DELETE` must carry an `Origin` header listed in `ALLOWED_ORIGIN` (a browser does this for you) |
| Ids in the path | Positive integers; anything else is `400` |
| Rate limit | `RATE_LIMIT_PER_MINUTE` requests per IP per minute (default 600) |

Status codes you will meet: `200` ok, `201` created, `204` done with no body, `400` bad input, `401` not signed in,
`404` not found, `409` conflict (duplicate or protected category), `413` file too large, `415` wrong content type,
`422` a statement could not be read, `429` too many wrong PINs.

## Session

| Method and path | Body | Result |
|---|---|---|
| `POST /api/login` (public) | `{ "pin": "1234" }` (exactly 4 digits) | `200 { ok: true }` and a session cookie. `401 wrong PIN` (with `retryAfterSeconds` once blocked), `429` when locked out, `503` when no PIN has been set |
| `POST /api/logout` | none | `200 { ok: true }`, cookie cleared |
| `GET /api/session` | none | `200 { authenticated: true }`, or `401` |
| `GET /api/health` (public) | none | `200 { ok: true }` |

The cookie is `httpOnly`, `SameSite=Strict`, 30 days sliding. In production it is named `__Host-session` and is `Secure`;
with `COOKIE_INSECURE_DEV=1` (or `dev:local`) it is plain `session`. Lockout rules are in
[explanation-architecture.md](explanation-architecture.md#signing-in).

## Transactions

A transaction is `{ id, date, amountCentavos, description, categoryId, categoryName, source, kind, importBatchId }`.
`source` is `manual`, `bpi`, `gcash` or `maribank`. `kind` is `expense`, `income`, `refund`, `transfer` or `ignored`;
only `expense` and `refund` count in totals (a refund subtracts).

### `GET /api/transactions`

Query parameters, all optional:

| Parameter | Meaning |
|---|---|
| `from`, `to` | Inclusive date range |
| `date` | One exact day. Wins over `from` and `to` |
| `categoryId` | One category |
| `q` | Search (up to 100 characters). Matches the description, case-insensitively. If it is a number it also matches the amount: `250` matches ₱250.00 to ₱250.99, while `250.5`, `250.50` or `1,250.50` match that exact amount; a leading `₱` is ignored |
| `batchId` | Only rows from one import (a UUID) |
| `page` | Starts at 1. Pages hold 50 rows, newest date first |

Returns `{ items, total, page, pageSize }`. Deleted rows never appear.

### Other transaction routes

| Method and path | Body | Result |
|---|---|---|
| `POST /api/transactions` | `{ amount (required), date?, description?, categoryId?, kind? }` | `201` the new row. `date` defaults to today, the category to Uncategorized, `kind` to `expense`. `description` is trimmed, up to 500 characters |
| `PATCH /api/transactions/:id` | any of the same fields | `200` the updated row. Only the fields you send change |
| `DELETE /api/transactions/:id` | none | `204`. A **soft** delete, see below |
| `POST /api/transactions/:id/restore` | none | `200` the row, or `404` if it was not deleted |
| `POST /api/transactions/batch-delete` | `{ "ids": [1, 2, 3] }` (1 to 500 ids) | `200 { deleted: n }`. Unknown or already deleted ids are skipped |
| `POST /api/transactions/batch-restore` | `{ "ids": [...] }` | `200 { restored: n }`. The Undo for a batch delete |

Soft-deleted rows are kept so Undo works, then removed for good after 24 hours (the server sweeps hourly; the Vercel build
sweeps on its next cold start and on the monthly cleanup).

## Categories and merchant rules

A category is `{ id, name, color, isSystem, transactionCount, ruleCount }`.

| Method and path | Body | Result |
|---|---|---|
| `GET /api/categories` | none | `{ items }` |
| `POST /api/categories` | `{ name, color? }` | `201`. Name 1 to 60 characters, unique ignoring case (`409` otherwise). Color is `#rrggbb`, default `#64748b` |
| `PATCH /api/categories/:id` | `{ name?, color? }` | `200`. The system category **Uncategorized** can change color but not name |
| `DELETE /api/categories/:id` | none | `200 { reassignedTransactions, reassignedRules }`. Moves everything that pointed at it (transactions, merchant rules, recurring expenses) to Uncategorized, in one step. Uncategorized itself cannot be deleted (`409`) |
| `GET /api/merchant-rules` | none | `{ items: [{ merchant, categoryId }] }` |
| `DELETE /api/merchant-rules?merchant=<name>` | none | `204`. Forgets one remembered merchant |

## Recurring expenses

A recurring expense is `{ id, description, amountCentavos, frequency, categoryId, categoryName, startDate, endDate,
perMonthCentavos, nextDue, ended }`. `frequency` is `monthly` or `yearly`; a yearly bill counts as one twelfth per month
(`perMonthCentavos`). How they enter totals is explained in
[explanation-recurring-and-monthly-cleanup.md](explanation-recurring-and-monthly-cleanup.md).

| Method and path | Body | Result |
|---|---|---|
| `GET /api/recurring` | none | `{ items }`, active ones first |
| `POST /api/recurring` | `{ description (1 to 200), amount, frequency, categoryId?, startDate?, endDate? }` | `201`. `startDate` defaults to today. `endDate` must not be before `startDate` |
| `PATCH /api/recurring/:id` | any of the same | `200`. Send `endDate: null` or `""` to make it open-ended again |
| `DELETE /api/recurring/:id` | none | `204` |

## Summary and trends

### `GET /api/summary?from=&to=`

Both dates or neither (default: this month, Manila). `from` must not be after `to`.

| Field | Meaning |
|---|---|
| `netCentavos` | Expenses minus refunds, plus recurring costs that fall in the range |
| `count` | Expense and refund rows in range (recurring bills are not rows) |
| `byCategory` | `[{ categoryId, name, color, netCentavos }]`, biggest first, recurring included |
| `trend` | `{ granularity: "day" \| "month", points: [{ bucket, netCentavos }] }`. Daily for ranges up to 62 days, else monthly. Transactions only |
| `recurring` | `{ totalCentavos, items: [{ id, description, categoryName, frequency, amountCentavos, costCentavos }] }`, only items with a cost in the range |
| `insights` | See below |

`insights` holds: `elapsedDays`, `averagePerDayCentavos`, `averageExpenseCentavos`, `medianExpenseCentavos`,
`largest`, `topExpenses` (the 10 biggest expenses, highest first, refunds excluded), `mostFrequent`, `topBySpend`,
`busiestDay`, `priciestWeekday` (only with 14 or more elapsed days), `small` (purchases under ₱200, only when there are
3 or more), `recurring` (same merchant and amount in 2 or more months, top 3), `uncategorized`, `refunds`, and `previous`
(the period to compare with: the previous calendar month or year when the range is exactly one, otherwise the same number of
days just before; `null` when that period is empty). Any part is `null` or empty when there is not enough data.

### `GET /api/trends?to=&months=`

Spending per month and category for the `months` months ending at the month of `to` (never past the current month).

| Parameter | Default | Rule |
|---|---|---|
| `to` | today | a real date |
| `months` | 6 | a whole number from 2 to 24 |

Returns `{ months: ["2026-06", ...], series: [{ categoryId, name, color, centavos: [...] }], totals: [...] }`. Arrays line
up by index, oldest month first, categories biggest first. Recurring bills are included in their months.

## Statement import

Walkthrough: [how to import a statement](howto-import-a-statement.md). Rules: [import reference](reference-import-and-categorising.md).

| Method and path | Body | Result |
|---|---|---|
| `POST /api/import/parse?bank=` | The PDF as the raw body, `Content-Type: application/pdf`. `bank` is optional: `gcash`, `bpi` or `maribank` (omit to detect) | `200` a **preview**. Nothing is saved |
| `POST /api/import/confirm` | `{ batchId, source, rows: [...] }` (1 to 2000 rows) | `201` `{ batchId, inserted, alreadyImported: false }`, or `200` with `alreadyImported: true` when that `batchId` was already saved |
| `GET /api/import/batches` | none | `{ items: [{ id, source, importedAt, count, edited }] }`, newest first |
| `DELETE /api/import/batches/:id` | none | `200 { deleted: n }`. Removes every row of that import, including ones you edited since |

Parse errors: `400` not a PDF, `413` over 10 MB, `422` for an encrypted file, an unreadable file, an unknown bank or a parser
timeout (the body carries a `code`: `not_pdf`, `encrypted`, `unreadable`, `unknown_bank`, `timeout`, `too_large`).

A **preview** is `{ batchId, bank, rows, cancelled, leftOut, errors, warnings, reconcile }`. Each row has `index`, `date`,
`description`, `amountCentavos`, `direction`, `kind`, `reason`, `review?`, `merchantKey`, `occurrenceIndex`, `duplicateOf`
(an existing transaction id, or `null`), `suggestedCategoryId`, `fromRule`, `guessed` and `include` (the default tick).

Each row you confirm is `{ date, description, amountCentavos, kind, categoryId, occurrenceIndex, remember }`. Every field is
validated again on the server; `remember: true` stores the merchant so future imports pre-fill its category.

## Monthly cleanup

`GET /api/cron/monthly` is not part of the app's own routes. On Vercel the function answers it before the app, and only
when the request carries `Authorization: Bearer <CRON_SECRET>`. Anything else gets `401`. It returns the report described in
[explanation-recurring-and-monthly-cleanup.md](explanation-recurring-and-monthly-cleanup.md#the-report).
