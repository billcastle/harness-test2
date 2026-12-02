# Statement import and automatic categories: reference

Exactly what the importer reads, how it decides what is spending, and how a category gets suggested. For the click-by-click
version see [how to import a statement](howto-import-a-statement.md); for the endpoints see [reference-api.md](reference-api.md#statement-import).

## Supported statements

| Bank | Statement | How it is read |
|---|---|---|
| **BPI** | Credit card | Text is character-spaced, so each cell is compacted first. Pages without text (announcements, interest examples) are skipped and listed in the reconcile summary |
| **GCash** | Transaction history | The useful part of sentence-like descriptions is kept (for example `Grab Philippines` out of `Payment to Grab Philippines, Merchant Transaction Number: ...`). The merchant reference number is dropped when matching merchants |
| **Maribank** | Savings account | Whether an amount went out or came in is decided by which column it sits in on the page |

The bank is detected from the text (GCash, then Maribank, then BPI). Choose one yourself if detection fails
(`422 unknown_bank`). If you choose a bank that does not match what was detected, the preview carries a warning but still
uses your choice. Files must be real PDFs under 10 MB and not password protected. The file is read and discarded; only rows you
confirm are stored.

## What the preview checks

Every statement is reconciled against its own totals where it prints them, and the result is shown as `reconcile`:

| Bank | Checked |
|---|---|
| BPI | Parsed purchases and credits against the statement's totals and amount due |
| GCash | Parsed debits and credits against the printed totals, plus every running-balance step (a mismatch is a warning naming the row) |
| Maribank | Outgoing and incoming totals and the closing balance |

Rows that could not be read are in `errors` and are never silently dropped. Odd-but-readable things are in `warnings`.

## Row kinds

Each parsed row gets a `kind`, a first guess you can change in the preview:

| Kind | Counts in totals | Ticked by default |
|---|---|---|
| `expense` | yes | yes |
| `refund` | yes, subtracts | yes |
| `income` | no | no |
| `transfer` | no (money moving between your own accounts) | no |
| `ignored` | no | no |

A row is also unticked when it duplicates something already saved (`duplicateOf` is set). Rows whose guess is uncertain
carry `review: true` so the preview can highlight them.

### Classification rules

The guesses come from `server/src/import/rules.json`: per bank and direction, the first matching pattern wins, otherwise a
default applies. It is plain data you can edit without touching code.

| Bank | Outgoing | Incoming |
|---|---|---|
| BPI | everything is an `expense` (card purchase) | everything is a `transfer` (card payment from your own bank) |
| GCash | `Payment to ...`, `Buy Load`, `Bills Payment` are `expense`; `Transfer from ...` is an `expense` marked for review (may be your own account); anything else is a reviewed `expense` | `Refund...` is a `refund`; `Transfer from System` is a `refund` marked for review; `Received GCash from BPI/BDO/Maribank` is a `transfer` marked for review; anything else is reviewed `income` |
| Maribank | rows naming the account holder and `Others...` rows are a `transfer` (the latter reviewed, usually a time-deposit placement); anything else is an `expense` | `Refund...` is a `refund`; rows naming the account holder are a `transfer`; `Interest` is `income`; `Others...` is reviewed `income`; anything else is reviewed `income` |

"Naming the account holder" is a literal text match on `Bill Castillo` in `rules.json`. For a different account holder, change
that pattern, or own-name transfers will be treated as expenses.

### Refunds that undo a purchase

Within one statement, a refund is matched with an earlier purchase of **the same amount from the same merchant** (one
purchase per refund, the closest one before it). A matched pair costs nothing, so **neither is offered for import**. They are
listed under `cancelled` with both dates. A refund with no matching purchase stays and reduces what you spent.

On a BPI statement, a credit that matches no purchase is a payment to the card. It is not spending, so it is listed under
`leftOut` (reason `credit card payment`) and not offered.

## Duplicates

Each row gets a fingerprint from the bank, date, amount, normalized description and an **occurrence number**. The occurrence
number counts identical rows within one statement (0, 1, 2 ...), so two genuinely identical same-day purchases are not mistaken
for a repeat. Importing an overlapping statement flags the rows you already have, and they start unticked.

## Suggested categories

Each previewed row gets `suggestedCategoryId` from the first of these that applies:

1. **A remembered merchant** (`fromRule: true`). Merchants are matched on a normalized key: lowercased, spaces collapsed,
   `Merchant Transaction Number: ...` and `INVNO:...` removed. `Payment to Google, Merchant Transaction Number: G31...` and
   `Payment to Google, Merchant Transaction Number: X99...` are the same merchant. Ticking **remember** on a row you confirm
   stores its merchant and category for next time. Remembered merchants are listed (and can be forgotten) on the Categories page.
2. **A keyword guess** (`guessed: true`), described next.
3. **Uncategorized**.

### The keyword guess

`server/src/import/guess.ts` looks for well-known names in the description and picks a category **from the ones you already
have**, matching by name, ignoring case. If you have no fitting category it falls back to Uncategorized; it never creates one.
Groups are tried in this order and the first match wins, so `GrabFood` is food before `Grab` is transport.

| Group | Examples it recognizes | Category names it will land in (first you have) |
|---|---|---|
| Food | GrabFood, Foodpanda, McDelivery, JFC, Jollibee, McDonald's, KFC, Starbucks, ZUS, Chowking, Shakey's, cafes, restaurants | Food, Food & Dining, Food and Drinks, Food & Drinks, Dining, Restaurants, Eating Out |
| Groceries | Puregold, Landers, S&R, supermarkets, 7-Eleven, Ministop, Alfamart | Groceries, Grocery, then the food names above |
| Transport | Grab, Move It, Angkas, Joyride, Lalamove, Uber, taxi, Beep, MRT/LRT, toll, Petron, Shell, Caltex, airlines | Transport, Transportation, Travel, Commute |
| Shopping | Shopee, Lazada, Zalora, Temu, Shein, Amazon, Uniqlo, IKEA | Shopping, Online Shopping |
| Subscriptions | Spotify, Google, Netflix, YouTube, iCloud, Apple, Disney, OpenAI, Adobe, Microsoft, GitHub | Subscriptions, Subscription, Streaming |
| Bills | Meralco, Maynilad, PLDT, Converge, Globe, Smart, DITO, `Load` | Bills, Bills & Utilities, Utilities |
| Health | Mercury Drug, Watsons, hospital, clinic, dental, pharmacy | Health, Healthcare, Medical, Pharmacy |
| Entertainment | cinema, Steam, PlayStation, Nintendo, Klook | Entertainment, Leisure |

Guessed rows show "category guessed, check it" in the preview. The same guesser runs in the
[monthly cleanup](explanation-recurring-and-monthly-cleanup.md) on rows that are still Uncategorized.

## Confirming and undoing

Confirming saves every ticked row in **one transaction**, so a failure saves nothing. The `batchId` makes it idempotent:
sending the same batch twice (a double click, a retry) saves it once. Each import is listed with its row count and how many
rows you edited afterwards. **Undo** deletes the whole batch permanently, edited rows included; merchants learned from it are
kept.
