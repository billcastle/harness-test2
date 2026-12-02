# How to organise categories and recurring expenses

Set up categories so imports fill themselves in, and track subscriptions and bills so they count every month without typing them.

## Prerequisites

The app running and signed in ([tutorial](tutorial-getting-started.md)).

## Set up categories

1. Open **Categories** and, under **Add a category**, type a name and click **Add category**. Names are 1 to 60 characters and
   must be unique ignoring case ("food" and "Food" clash).
2. Pick a color with the round swatch. New categories start with a color no other category uses; keep it distinct, because the
   charts rely on color to tell categories apart.
3. **Rename** a category by clicking its name. **Recolor** it with its swatch. Uncategorized can be recolored but not renamed.
4. **Delete** with **Delete...**. The dialog says how many transactions and remembered merchants will move to Uncategorized, and
   nothing is lost except the category itself. Confirm with **Delete category**.

Tip: the automatic category guesser recognizes names like Food, Food and Drinks, Transport, Shopping, Subscription,
Utilities, Health and Entertainment. Use those words (singular or plural) and imports and the monthly cleanup will start
filling them in. The full list is in the [import reference](reference-import-and-categorising.md#the-keyword-guess).

## Teach the app your merchants

When you import a statement, tick **Remember** next to a row's category. From then on that merchant (reference numbers ignored)
is pre-filled on every import and by the monthly cleanup.

To review or undo this, scroll to **Remembered merchants** on the Categories page. Use **Search merchants** to find one and
**Forget** to remove it; you can teach it again on the next import.

## Track a subscription or bill

1. Open **Recurring** and click **Add recurring**.
2. Fill in:
   - **Name**: what it is (Netflix, Rent, Internet).
   - **Amount**: what each charge costs, such as `549`. For a yearly bill enter the yearly amount.
   - **Repeats**: **Every month** or **Every year**.
   - **Category**.
   - **First charge**: it counts from this month onward.
   - **Last charge (optional)**: leave empty while it continues.
3. Click **Add recurring expense**.

Each recurring item shows its next charge date. A yearly bill counts as a twelfth each month. It never counts for months that have
not started.

## Stop or change a recurring expense

- **Price changed:** use the pencil to edit the amount. The new amount applies to all months it covers, so for an accurate
  history, end the old one (set **Last charge**) and add a new one starting at the change.
- **Cancelled subscription:** edit it and set **Last charge** to the last month you paid. It stays in past months, stops after, and
  shows an **Ended** badge.
- **Added by mistake:** use the trash icon, then **Delete**.

## Avoid counting a bill twice

A bill that is both a recurring expense and an imported transaction counts twice. Either untick it during import, or let the
[monthly cleanup](explanation-recurring-and-monthly-cleanup.md) fold repeating charges into recurring items for you.

## Verification

- On **Overview**, a **Recurring in this period** table lists each bill with its cost for the selected range, with a card for the
  total and one for the most expensive.
- The **Recurring** page's top card shows what all active bills come to in a month.

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| "a category with that name already exists" | Names are unique ignoring case. Pick another or rename the existing one |
| Two categories look the same in the charts | Their colors match. Recolor one with its swatch |
| Recurring shows 0 for a month | It starts after that month, ended before it, or the month is in the future |
| A new recurring entry appeared that you did not add | The monthly cleanup created it from a repeating charge. Check the Recurring page and delete it if it is not a bill |

## Related

[Recurring expenses and the monthly cleanup](explanation-recurring-and-monthly-cleanup.md) · [API: categories and recurring](reference-api.md#categories-and-merchant-rules)
