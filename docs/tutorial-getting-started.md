# Tutorial: run the expense tracker and record your first month

In about ten minutes you will have the app running on your own computer, with an expense added, a category created and a
subscription tracked. You do not need a database: a local one is created for you in a folder.

## What you'll need

- **Node.js 22 or newer** (`node --version` should print `v22` or higher). Get it from [nodejs.org](https://nodejs.org).
- **Two terminal windows**, both opened in this project's folder.

## Step 1: Start the API

In the first terminal:

```bash
cd server
npm install
npm run dev:local
```

`npm install` downloads the libraries (once). `dev:local` starts the API on port 3000 with a database stored in
`server/.pglite-data` and sets your PIN to `1234` the first time.

You will see a line ending in `Server listening at http://127.0.0.1:3000`. Leave this terminal running.

## Step 2: Start the web app and sign in

In the second terminal:

```bash
cd web
npm install
npm run dev
```

Open **http://localhost:5173**. You see a PIN box. Type `1234`. You are in: the **Overview** page shows the current month with
a total of ₱0.00, because there is nothing to count yet.

> **Using another PIN?** Stop the API and start it again with `DEV_PIN=4821 npm run dev:local`.

## Step 3: Add your first expense

The **Transactions** section at the bottom of the Overview has a row of fields: **Amount**, **Category**, **Description**, **Date**.
(On a phone, tap **Add expense** at the top instead.)

1. Click **Amount** and type `250.50`.
2. Press `Tab` to move to **Category**, `Tab` again to **Description**, and type `Lunch`.
3. Press `Enter`.

The row appears in the list, flashes briefly, and the big total at the top now reads **₱250.50**. The form clears and puts the
cursor back in **Amount**, ready for the next one. Add two or three more (a taxi fare, a coffee) to make the totals interesting.

Mistyped something? Click any cell in the list (date, description, category or amount) to edit it in place. `Enter` saves, `Esc`
cancels.

## Step 4: Create a category and use it

New expenses land in **Uncategorized** until you say otherwise.

1. Click **Categories** in the top navigation.
2. Under **Add a category**, type `Food and Drinks` and click **Add category**. (The round swatch picks a color; the app already
   suggests one no other category is using.)
3. Go back to **Overview**, click the category cell of your Lunch row and choose **Food and Drinks**.

Scroll up: the **Spending by category** pie now has a slice for it, and the legend names it with its amount and share.

## Step 5: Track a subscription

Subscriptions are not purchases you type each month; they count automatically.

1. Click **Recurring**, then **Add recurring**.
2. Fill in **Name** `Netflix`, **Amount** `549`, **Repeats** `Every month`, and a **Category**. Leave **First charge** as today.
3. Click **Add recurring expense**.

Go back to **Overview**. The total includes ₱549.00, and a **Recurring in this period** table lists Netflix with a card for the
total. Pick another month in the **Month** drop-down and the recurring cost follows the months it applies to.

## Step 6 (optional): Import a bank statement

Have a BPI credit card, GCash or Maribank statement PDF? Click **Import**, choose the file and review what was found. Nothing is
saved until you confirm. The full walkthrough is [how to import a statement](howto-import-a-statement.md).

## What you built

You now have a running tracker with a manual expense, a category, a recurring subscription and a monthly overview, all stored on
your machine. From here:

- Bring in real data: [how to import a statement](howto-import-a-statement.md).
- Tidy things: [how to organise categories and recurring expenses](howto-organise-categories-and-recurring.md) and
  [how to search, filter and delete transactions](howto-search-filter-and-delete.md).
- Put it online with your own PIN: [DEPLOY-CHECKLIST.md](../deploy/DEPLOY-CHECKLIST.md).
- Understand the design: [how the app fits together](explanation-architecture.md).

## If something goes wrong

| What you see | Fix |
|---|---|
| `Cannot find module` or a missing library | Run `npm install` again in that folder |
| The PIN box says wrong PIN | The PIN is `1234` unless you started with `DEV_PIN`. Five wrong tries lock you out for a minute; restart the API with `DEV_PIN=1234 npm run dev:local` to reset it |
| The page loads but nothing saves | The web app must be opened at `http://localhost:5173` exactly (the API only accepts that address) |
| Port 3000 or 5173 is already in use | Stop the other program, or start the API with `PORT=3001` and the web app with `API_URL=http://127.0.0.1:3001 npm run dev` |
