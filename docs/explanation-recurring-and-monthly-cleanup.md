# Recurring expenses and the monthly cleanup

Two ideas that work together: a **recurring expense** is a standing bill that counts every month without being a transaction,
and the **monthly cleanup** is a job that finds repeating charges in your history, turns them into recurring expenses, and tidies
a few other things. This page explains how they behave and why. To do the tasks, see
[how to organise categories and recurring expenses](howto-organise-categories-and-recurring.md).

## Recurring expenses

A subscription or bill is a standing amount, not a dated event, so it lives in its own list (`recurring_expenses`) instead of
as twelve rows a year.

- **Monthly** bills count in full each month. **Yearly** bills count as one twelfth each month, so a ₱12,000 insurance shows as
  ₱1,000 a month rather than a spike in one month.
- A bill applies from the **month of its start date** through the month of its end date (or still running), and **never into
  future months**: nothing is projected. A bill that starts on the 20th still counts for the whole month it began in.
- For a custom date range the cost is pro-rated by days; whole months count in full.
- Recurring costs are added to the total and to their category on the Overview, and appear in their own table with a card for
  the total and for the most expensive one.

**The double-count trap.** A recurring bill that also appears as a transaction (because you imported a statement containing it) is
counted twice. Either leave that charge out of the import, or let the cleanup move it, which is what the next section does.

## The monthly cleanup

On Vercel a cron entry calls `GET /api/cron/monthly` at 00:00 UTC on the 1st (8am in Manila). It needs the `CRON_SECRET`
environment variable and answers `401` without it. You can also trigger it yourself:

```bash
curl -H "Authorization: Bearer $CRON_SECRET" https://your-site/api/cron/monthly
```

It is built to be safe to run again and again, and to do nothing it is not sure about. Each run does five things in order.

### 1. Tidy descriptions

Collapses stray spaces ("  Cafe   Uno " becomes "Cafe Uno") in transactions and recurring expenses.

### 2. Categorize what is still Uncategorized

For each Uncategorized transaction it tries a remembered merchant first, then the keyword guess described in
[the import reference](reference-import-and-categorising.md#the-keyword-guess), choosing among the categories you already have.
Anything it cannot place stays Uncategorized. It never touches a transaction you categorized.

### 3. Turn repeating charges into recurring expenses

A group of expenses with the same merchant and the same amount is treated as a bill only when the pattern is unmistakable:

| Looks like | Rule |
|---|---|
| Monthly | 3 or more charges, exactly one per month, in consecutive months with no gap, and the latest within the last two months |
| Yearly | 2 or more charges about a year apart (within 10 days of 365), the latest within about 13 months |

When a group matches:

- if no recurring expense exists for that merchant, one is **created**, starting at the earliest charge, in the group's most
  common category;
- the group's transactions are **removed from the list** (soft deleted), so the bill is counted once, by the recurring entry.
  Totals for past months stay essentially the same, because the recurring cost applies from the first month;
- if the merchant is already recurring at the **same amount**, nothing is created but its transactions are still removed;
- if the merchant is already recurring at a **different amount**, the group is left alone, since that is probably a price change
  you handled by hand.

Anything looser is skipped on purpose: a daily coffee (many per month), a charge with a missing month, a bill that stopped long ago.

### 4. Remember merchants

A merchant that has gone to the same category at least three times, and has no rule yet, becomes a remembered merchant so the next
import pre-fills it. A merchant seen in two categories learns nothing.

### 5. Housekeeping

Removes deleted transactions older than 24 hours, expired sessions and stale login counters.

### The report

The call returns what happened, and the function log records it:

```json
{
  "tidied": 0,
  "categorized": 55,
  "recurringCreated": [{ "description": "Google", "amountCentavos": 37900, "frequency": "monthly" }],
  "transactionsMoved": 11,
  "rulesLearned": 4,
  "purged": { "transactions": 0, "sessions": 0 }
}
```

## Trade-offs to keep in mind

- **Conservative on purpose.** It will miss a bill with a missing month rather than risk removing real purchases. The cost of a
  false positive is a hidden transaction; the cost of a miss is one you can add by hand.
- **Moved transactions are not permanent history.** After 24 hours they are purged, and the recurring entry stands in for them.
  Re-importing an old statement brings them back as transactions, so leave recurring charges out of re-imports.
- **Look at the report once.** Review new entries on the Recurring page after the first run. A fixed monthly transfer to a person
  can look exactly like a bill; delete the entry if it is not one.
- **Cleanup is Vercel's job.** The `/api/cron/monthly` endpoint exists only in the Vercel entry (`server/src/vercel.ts`). Local
  development and the Docker deploy have no schedule and no endpoint; to run it there, call `runMonthlyMaintenance(db, new Date())`
  from `server/src/maintenance/monthly.ts` in a small script.
