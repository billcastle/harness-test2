# Deploy checklist: what only you can do

The code is ready and pushed to `https://github.com/billcastle/harness-test2.git`. These steps need your accounts,
your secrets and your PIN, so they cannot be done for you. Tick them off in order. Details and background are in
[VERCEL.md](./VERCEL.md).

Time needed: about 20 minutes. Cost: free tiers of Neon and Vercel are enough.

---

## 0. Before you start

- [ ] A **GitHub** account with access to the repo above (you have this).
- [ ] A **Neon** account (neon.com) for the Postgres database.
- [ ] A **Vercel** account (vercel.com), signed in with GitHub.
- [ ] Node.js on your own machine (only needed for step 5, setting the PIN).
- [ ] Optional: a domain or subdomain you control. You can start with the free `*.vercel.app` address.

## 1. Create the database (Neon)

- [ ] In Neon, create a project. Pick the region closest to you (Singapore if available).
- [ ] Open **Connection details** and turn **Connection pooling** on.
- [ ] Copy the **pooled** connection string. Its host contains `-pooler`. It looks like
      `postgresql://user:password@ep-xxxx-pooler.region.aws.neon.tech/neondb?sslmode=require`.
- [ ] Keep it somewhere safe (a password manager). This is the `DATABASE_URL`. Anyone with it can read all your expenses.

## 2. Import the repo (Vercel)

- [ ] Vercel dashboard, **Add New**, **Project**, pick `billcastle/harness-test2`.
- [ ] Framework preset: **Other**. Leave the build and install commands alone: `vercel.json` sets them.
- [ ] **Do not deploy yet.** Add the environment variables first (step 3), or the first deploy will fail to start.

## 3. Add environment variables (Vercel, Production)

| Name | Value | Notes |
|---|---|---|
| `DATABASE_URL` | the pooled Neon string from step 1 | required |
| `ALLOWED_ORIGIN` | the exact site address, e.g. `https://harness-test2.vercel.app` | required. Must match the address you open in the browser: `https`, no trailing slash. Change it if you add a custom domain later. |
| `TRUST_PROXY` | `true` | required. Lets the PIN lockout see the real visitor address on Vercel. |
| `CRON_SECRET` | a long random string, made with `openssl rand -hex 32` | required for the monthly cleanup. Without it the cleanup refuses to run. |
| `RATE_LIMIT_PER_MINUTE` | `600` | optional. That is already the default. |

- [ ] All four required variables are set for **Production**.
- [ ] Click **Deploy**.

## 3b. Find the real address

- [ ] After the first deploy, note the address Vercel gives you. If it differs from what you put in `ALLOWED_ORIGIN`,
      correct the variable and **redeploy** (Deployments, the latest one, Redeploy). A wrong origin makes every save fail.

## 4. Optional: your own subdomain (e.g. `expenses.yourdomain.com`)

Skip this if the free `*.vercel.app` address is fine. You need a domain you own (about 10 USD a year at any registrar).
A **subdomain** is the easy route: it is one DNS record on your existing domain and does not touch your website or email.

**Before you start:** know where your domain's DNS is managed. That is usually the registrar you bought it from
(Namecheap, GoDaddy, Google Domains/Squarespace, Cloudflare, Porkbun ...), or Cloudflare if you moved the nameservers there.

### 4a. Tell Vercel about the subdomain

- [ ] Vercel dashboard, open the project, **Settings**, **Domains**.
- [ ] Type the full subdomain, for example `expenses.yourdomain.com`, and click **Add**.
- [ ] Choose the option **Connect to an environment: Production** if it asks.
- [ ] Vercel now shows the domain as **Invalid Configuration** with a DNS record to create. Leave this tab open.
      Write down the **Type** (`CNAME`), the **Name** (`expenses`) and the **Value** exactly as Vercel shows it.
      The value is often `cname.vercel-dns.com`, but newer projects get a project-specific value. Always copy yours.

### 4b. Create the DNS record at your DNS provider

- [ ] Sign in to the place that manages your DNS and open the **DNS records** page for your domain
      (it may be called DNS, Advanced DNS, Manage DNS or Zone editor).
- [ ] Add a new record:

      | Field | Value |
      |---|---|
      | Type | `CNAME` |
      | Name / Host | just the subdomain part: `expenses` (not the whole `expenses.yourdomain.com`, unless your provider's form insists on the full name) |
      | Value / Target / Points to | the value Vercel showed, e.g. `cname.vercel-dns.com` (no `https://`) |
      | TTL | Auto, or 300 |

- [ ] Provider notes:
  - **Cloudflare:** set the proxy status to **DNS only** (grey cloud), not Proxied (orange cloud). Proxying can stop Vercel from issuing the certificate.
  - **GoDaddy / Namecheap / Squarespace:** the Name field takes only `expenses`. Some add the domain for you and some show a trailing dot; either way, do not type the domain twice.
  - **A record already exists for that name:** delete or edit it. A name cannot have both an A record and a CNAME.
  - **Domain bought through Vercel:** skip this step. Vercel adds the record for you.
- [ ] Save the record.

### 4c. Wait, then confirm

- [ ] Go back to Vercel, **Settings**, **Domains**, and click **Refresh** next to the domain.
      It usually turns to **Valid Configuration** within a few minutes. DNS can take up to an hour, rarely longer.
- [ ] Optional check from a terminal: `dig +short CNAME expenses.yourdomain.com` should print the value you entered.
- [ ] Vercel issues the HTTPS certificate on its own once the record is valid. Then
      `https://expenses.yourdomain.com` opens the app (it may show a certificate warning for a minute or two first).

### 4d. Make the app accept the new address

The app only accepts changes (saving, deleting, importing) from the exact address in `ALLOWED_ORIGIN`.

- [ ] Vercel, **Settings**, **Environment Variables**: edit `ALLOWED_ORIGIN` to `https://expenses.yourdomain.com`
      (https, no trailing slash, the subdomain exactly as you type it in the browser).
      To keep both addresses working, separate them with a comma: `https://expenses.yourdomain.com,https://harness-test2.vercel.app`.
- [ ] **Redeploy** (Deployments, the latest one, the three-dot menu, **Redeploy**). Variable changes only apply to new deployments.
- [ ] Open the new address, sign in with your PIN and try adding an expense. If saving fails, the usual cause is a typo in `ALLOWED_ORIGIN`.

### Using the bare domain instead (not recommended)

`yourdomain.com` with no subdomain needs an **A record** (Vercel shows the IP) instead of a CNAME and can clash with an
existing website or email setup. Use a subdomain unless this domain is only for this app.

## 5. Set your PIN (from your own machine, once)

The database tables are created on the first request, so open the site once first.

- [ ] Open the deployed site in a browser. It will show a PIN screen. That is expected: no PIN exists yet.
- [ ] In a terminal on your machine:
      ```
      cd server
      npm ci
      DATABASE_URL='<the pooled Neon string>' npm run reset-pin
      ```
- [ ] Type a 4-digit PIN at the hidden prompt. Run the same command any time you need to reset it.
- [ ] Sign in on the site with that PIN.

## 6. Bring your data over

Your current data lives only in the local file `server/.pglite-data` and is **not** uploaded by deploying.

- [ ] Open **Import** on the deployed site and upload `bpi.pdf`, `gcash.pdf` and `maribank.pdf` from your `statements/` folder.
      Check each preview, then confirm.
- [ ] Re-create your categories first if you want the automatic category guessing to work (it only uses categories that exist):
      for example Food and Drinks, Transport, Shopping, Subscription, Utilities, Health, Entertainment.
      Recurring bills you added by hand on the Recurring page also need to be added again.

## 7. Check the monthly cleanup

The schedule is registered by the build: once a month at 00:00 UTC on the 1st (8am in Manila).

- [ ] Vercel project, **Settings**, **Cron Jobs**: confirm `/api/cron/monthly` is listed.
- [ ] Run it once by hand to see it work:
      ```
      curl -H "Authorization: Bearer <your CRON_SECRET>" https://<your-site>/api/cron/monthly
      ```
      A JSON report comes back (what it categorised, which recurring items it added). Without the header it answers `401`.
- [ ] Read the report. It moves repeating charges (same merchant and amount, three or more months in a row) out of the
      transaction list into Recurring. Check those entries on the Recurring page and delete any that are not real bills.

## 8. Backups (your choice, but do one)

Neon's free plan keeps only a short history.

- [ ] Take a copy when you like: `pg_dump "<neon string>" | gzip > expenses-$(date +%F).sql.gz`
      (`brew install postgresql@17` provides `pg_dump`). Store it somewhere encrypted.

---

## Things that were never tested on Vercel

These worked locally but nobody has run them on Vercel yet. If something breaks on the first deploy, look here first.

| Symptom | Likely cause and what to try |
|---|---|
| `/api` returns 404 | Route handling for the `/api` function. Check `.vercel/output/config.json` in the build log. |
| PDF import times out | The function asks for a 30 second limit, but the Hobby plan may cap it lower. Try a smaller PDF, or upgrade the plan. |
| Everything fails to save | `ALLOWED_ORIGIN` does not exactly match the address in the browser. |
| First request after a quiet period is slow | Neon wakes its database from sleep. Wait a few seconds and retry. |
| Build fails on the runtime version | `nodejs22.x` in `deploy/build-vercel.mjs` may not match what Vercel offers. |
| Cron never shows up under Settings, Cron Jobs | Confirm the build output kept the `crons` entry and that your Vercel plan allows monthly schedules. Check Vercel's current documentation for schedules, since I could not open it. |
| PIN screen rejects the right PIN | Too many wrong tries trigger a lockout that grows from 1 to 60 minutes. Wait, or run `npm run reset-pin` again. |

## Keep it private

- [ ] Keep the GitHub repo **private**. The code has no secrets, but there is no reason to expose it.
- [ ] Never commit `.env`, the Neon string, `CRON_SECRET` or your statements. `statements/` and `.env` are already git-ignored.
- [ ] If the Neon string or `CRON_SECRET` ever leaks, rotate it (Neon: reset the password; Vercel: change the variable and redeploy).
