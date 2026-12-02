# How to import a bank statement

Turn a BPI credit card, GCash or Maribank PDF into transactions, with the right categories, without double-counting anything.

## Prerequisites

- The app running and signed in ([tutorial](tutorial-getting-started.md) if not).
- A statement PDF from BPI (credit card), GCash (transaction history) or Maribank (savings account). It must be a real PDF under
  10 MB and not password protected.
- Your categories created first (**Categories** tab). Suggestions only use categories that exist, so a "Transport" category must
  exist before Grab can be suggested into it.

## Steps

1. **Open the Import tab** and, if you like, pick the **Bank**. Leaving **Detect automatically** works for all three.

2. **Choose the file.** Click **Choose PDF statement** (or drop the PDF on the box). Reading takes a few seconds. The file is
   not stored.

3. **Read the preview.** Nothing is saved yet. Look at, in this order:
   - **Worth knowing**: warnings, for example a running-balance mismatch on a GCash row. A statement that does not reconcile with
     its own printed totals is flagged here.
   - **Left out of this import**: card payments (BPI) and purchase-and-refund pairs that cancel out. They are not spending, so they
     are not offered.
   - Rows marked **Check**: the app was unsure whether it is spending, a transfer or income.
   - Rows marked **Possible duplicate**: you already have this row. They start unticked; **View existing** shows the original.

4. **Fix the rows.** For each one you can:
   - untick **Include** to leave it out (transfers to yourself, incoming money and duplicates start unticked);
   - change **Type** (expense, refund, income, transfer, ignored). Only expense and refund count in totals;
   - change **Category**. Rows marked "category guessed, check it" came from a keyword guess; rows marked "category from your
     earlier choice" came from a remembered merchant;
   - tick **Remember** to store the category for that merchant, so the next import fills it in.

5. **Click Import N transactions.** You land on the Overview filtered to exactly that import, with a toast saying how many were
   saved.

   ```text
   Imported 263 transactions.
   ```

6. **Check the total**, then use **Show everything** to return to your normal view.

## Verification

- The Overview total for the statement's period matches what you expect, and **Past imports** (bottom of the Import tab) lists the
  batch with its row count.
- Importing the same file again flags every row as a possible duplicate and unticks them all, so nothing is added twice.

## Undo an import

Under **Past imports**, click **View** to see a batch's rows or **Undo...** then **Delete N** to remove the whole batch for good,
including rows you edited since. Merchants you asked to remember are kept.

## Troubleshooting

| Message or symptom | What to do |
|---|---|
| That is not a PDF file | Pick the `.pdf` itself. The app checks the file's contents, not its name |
| That file is larger than 10 MB | Export a shorter period from the bank |
| This PDF is password protected | Remove the password in a PDF viewer, then try again |
| This file could not be read as a PDF, or "it may be too complex" | The file is damaged or unusual. Download the statement again; if it persists, add those transactions manually |
| Reading this statement took too long | Export a shorter period and try again |
| Could not tell which bank this statement is from | Choose the **Bank** yourself and upload again |
| Warning: "You chose X, but this looks like a Y statement" | You picked the wrong bank. Check the preview carefully or choose again |
| Everything is Uncategorized | Create categories first, or choose a category per row and tick **Remember** |
| Own-name transfers show as spending on Maribank | The rule matches a name written in `server/src/import/rules.json`; see the [import reference](reference-import-and-categorising.md#classification-rules) |
| A recurring bill is counted twice | Untick it here, or let the [monthly cleanup](explanation-recurring-and-monthly-cleanup.md) move it into Recurring |

## Related

[Import reference](reference-import-and-categorising.md) · [API: statement import](reference-api.md#statement-import) ·
[Organise categories and recurring expenses](howto-organise-categories-and-recurring.md)
