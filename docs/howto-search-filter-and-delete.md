# How to search, filter and delete transactions

Find specific transactions in the Overview, narrow them by amount, day or category, and remove one or many with an Undo.

## Prerequisites

The app running and signed in, with some transactions ([tutorial](tutorial-getting-started.md)).

## Choose the period

The **Date range** menu at the top of the Overview offers **Current month**, **This year**, **All time** and **Custom range**.
With **Current month** a **Month** menu picks any month of this year. The summary, charts and transaction list all follow it.
The range is kept in the address bar, and the app remembers it when you visit another tab and come back.

## Search by description or amount

Type in **Search description or amount**; the list updates a moment after you stop typing.

| You type | You get |
|---|---|
| `grab` | Descriptions containing "grab", any case |
| `250` | Amounts from ₱250.00 to ₱250.99, plus descriptions containing "250" |
| `250.50` or `250.5` | Exactly ₱250.50, plus matching descriptions |
| `1,250.50` or `₱1250` | Same rules, commas and the peso sign ignored |

## Filter by one day

Use **Filter by date** to see a single day. It ignores the date range while it is set, so you can look at any day without changing
your period. A line below the filters says which day is showing. Click the **X** next to the date to clear it. Changing the date
range also clears it.

## Filter by category

Use **Filter by category**. Choose **All categories** to remove the filter. Search, day and category combine: a transaction must
match all of them. **Clear filters** on the empty message resets everything at once.

## Edit a transaction

- **Desktop:** click a cell (date, description, category or amount) to edit it in place. `Enter` saves, `Esc` cancels. The pencil
  icon opens a sheet that also changes the **type** (expense, refund, income, transfer, ignored).
- **Phone and tablet:** tap a row to open the same sheet.

## Delete one transaction

Click the trash icon, then **Delete** to confirm (**Keep** cancels). A message appears with **Undo** for about five seconds.
Deleted rows are kept for 24 hours before they are removed for good.

## Delete several at once

1. Tick the checkbox on each row. On a desktop the checkbox in the table header selects the whole page; on a phone or tablet use
   **Select all on this page**. Ticking a row's checkbox does not open the editor.
2. A bar shows **N selected** with **Clear** and **Delete selected** (on a phone it stays at the bottom of the screen).
3. Click **Delete selected**, then **Delete N** to confirm, or **Keep** to back out.
4. Use **Undo** in the message to bring them all back.

Selection only covers the page you are on, and it clears when you change page, filter or range, so you cannot delete rows you
cannot see.

## Verification

After a delete, the total at the top changes and the row count under the table drops. After **Undo**, both return.

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| Search finds nothing for a date you typed | Dates are not part of the search box. Use **Filter by date** |
| A transaction you know exists is missing | Check the date range, the day filter and the category filter. **Clear filters** resets the last two |
| Undo did not appear in time | Deleted rows stay recoverable for 24 hours only through the API: `POST /api/transactions/:id/restore` (see the [API reference](reference-api.md#other-transaction-routes)) |
| "Could not delete" | A network problem. Nothing was deleted; try again |

## Related

[API: transactions](reference-api.md#transactions) · [Import a statement](howto-import-a-statement.md)
